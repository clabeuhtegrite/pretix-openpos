# Fonctionnement de pretix-openpos

Documentation de fonctionnement du plugin, version 0.30.0. Elle couvre trois
choses, dans cet ordre : ce que le plugin ajoute à pretix, comment le mettre en
service, et ce qui se passe exactement quand un bénévole encaisse.

Pour l'argumentaire, le périmètre et ce qui est délibérément absent (hors ligne,
remboursements, impression), voir le [README](../README.md).

---

## 1. Vue d'ensemble

Le produit est en deux morceaux qui ne partagent aucun code :

| Morceau | Où il vit | Ce qu'il fait |
|---|---|---|
| **Plugin pretix** (`pretix_openpos/`) | Dans le process pretix | Canal de vente, API caisse, journal, écrans back-office |
| **PWA** (`frontend/`) | Dans le navigateur de la tablette | Catalogue, panier, pavé numérique, scan, recette |

La PWA est compilée par Vite dans le répertoire statique du plugin
(`pretix_openpos/static/pretix_openpos/pwa/`) et servie par Django. Il n'y a pas
de second serveur à déployer : **un seul conteneur pretix**, qui sert le back-office,
l'API et la caisse.

```
Tablette / téléphone                        Serveur pretix
┌──────────────────────────┐               ┌──────────────────────────────────┐
│  PWA React + TypeScript  │               │  pretix_openpos                  │
│                          │  Device token │                                  │
│  écran de vente          │──────────────▶│  GET  /openpos/config            │
│  panier (centimes)       │               │  GET  /openpos/catalog           │
│  pavé de paiement        │◀──────────────│  POST /openpos/checkout          │
│  scan QR (jsQR)          │  commande +   │  GET  /openpos/summary           │
│  historique + annulation │  verdict      │  GET  /openpos/attendance        │
│  recette de l'événement  │               │  GET  /openpos/history           │
│  caisse espèces          │               │  POST /openpos/cancel            │
│                          │               │  GET  /openpos/drawer (+4 POST)  │
└──────────────────────────┘               │  ├─ OrderCreateSerializer        │
        localStorage :                     │  ├─ journal PosSale (chaîné)     │
        token, caissier                    │  └─ perform_checkin()            │
                                           └──────────────────────────────────┘
```

Deux principes gouvernent tout le reste :

1. **Le client n'envoie jamais de prix.** Il envoie des identifiants de produit
   et des quantités ; le serveur seul décide de ce que ça coûte.
2. **Chaque encaissement porte une clé d'idempotence.** Un timeout qui avait en
   réalité abouti renvoie la vente d'origine au lieu d'en créer une seconde.

---

## 2. Ce que le plugin ajoute à pretix

Tout est branché par signaux dans [signals.py](../pretix_openpos/signals.py), lui-même
chargé par `PluginApp.ready()` ([apps.py](../pretix_openpos/apps.py)).

### 2.1 Un canal de vente `openpos`

[channels.py](../pretix_openpos/channels.py) déclare un `SalesChannelType`. C'est la
manière native de pretix pour séparer le catalogue du guichet de celui de la
billetterie en ligne : chaque produit porte une case « Open POS » dans
*Disponibilité*.

Attention au défaut, qui n'est pas celui qu'on suppose : pretix met un produit
sur **tous** les canaux tant qu'on ne lui dit pas le contraire, donc tout le
catalogue remonte à la caisse au départ. Les cases ne servent qu'aux produits
qu'on restreint — pour en garder un hors du guichet, ou pour en créer un qui
n'existe *que* là.

**Ce que la grille propose**, c'est ce que la boutique de pretix mettrait en
vente sur ce canal, à l'instant : un produit activé, coché Open POS, dans sa
période de vente, pas masqué sans bon, vendu seul ; dans une série, pas
désactivé pour la date du soir ni hors de la période de vente de cette date ;
et **les mêmes règles sur chaque déclinaison**. La vente en direct et le
lecteur de carte refusent sur la même réponse, tirée de la même fonction
(`on_sale_now`, dans [catalog.py](../pretix_openpos/api/catalog.py)) : la
grille ne propose rien que le paiement refuserait, et un produit retiré de la
vente dans pretix quitte la grille au rafraîchissement suivant (§6.2, une
minute au plus, caisse au repos).

Le filtre de pretix (`filter_available`) ne suffit pas à lui seul, et la
caisse s'y arrêtait : il garde un produit hors période réglé « Show product
with info on why it's unavailable », pour que la boutique l'affiche grisé avec
la raison, et la caisse le vendait comme si de rien n'était ; il ne connaît pas
les réglages par date d'une série ; et il ne regarde pas les déclinaisons, dont
la caisse ne lisait que l'interrupteur. Une déclinaison retirée du canal Open
POS, passée sa date de fin ou masquée sans bon restait sur la grille, et se
vendait. Deux choses restent volontairement : un produit qui **exige un bon**
(pretix le montre avec une note ; au guichet, c'est le bénévole qui vérifie,
§5ter) et un produit **sans quota**, montré « Épuisé » plutôt que caché (§10).

Propriétés notables :

- `default_created = True` — le canal est créé pour chaque organisateur, la case
  apparaît sans configuration manuelle. (Pour les organisateurs créés *avant*
  l'installation du plugin, `get_pos_channel()` le crée à la volée au premier
  appel API.)
- `multiple_allowed = False` — un seul canal caisse par organisateur ; distinguer
  les stands est un sujet de reporting, traité par le device.
- `unlimited_items_per_order = True` — un bénévole vend plus d'articles d'un coup
  qu'un client web n'a le droit d'en mettre au panier.
- `discounts_supported = False`, `customer_accounts_supported = False` — les
  remises automatiques et les comptes client sont des mécaniques web.
- `required_event_plugin = "pretix_openpos"` — le canal disparaît des événements
  qui ne font pas de caisse.

### 2.2 Deux moyens de paiement

[payment.py](../pretix_openpos/payment.py) enregistre `openpos_cash` et
`openpos_card`. Ils existent pour une seule raison : que la répartition
espèces/carte apparaisse dans les vues et rapports natifs de pretix, sans que la
caisse tienne une comptabilité parallèle.

Une vente carte est de ce point de vue une vente carte, qu'elle ait été validée
par le lecteur d'une caisse ou prise sur le téléphone d'un bénévole. Ce qui
distingue les deux — la transaction SumUp, et de quoi la rembourser — vit à
côté, dans `PosTerminalPayment` (§5quinquies), plutôt que dans le journal :
le journal dit ce que le tiroir a fait.

L'argent est **toujours encaissé avant** que la commande n'existe, donc ces
prestataires ne participent jamais à un tunnel de paiement interactif :
`is_allowed()` renvoie `False` en dur (jamais proposés dans la boutique),
`is_enabled` renvoie `True` (pour que l'identifiant se résolve quand l'API crée
une commande déjà payée).

`payment_control_render()` affiche « reçu / rendu » sur la page de commande du
back-office.

`openpos_card` sait aussi **rendre l'argent depuis pretix** : pour une carte
qu'un lecteur de l'organisateur a encaissée, `payment_refund_supported()` fait
proposer « Montant total » dans la fenêtre de remboursement de pretix, et
`execute_refund()` envoie le remboursement à SumUp, comme la caisse le fait
quand elle annule (§5bis, *Une vente annulée depuis pretix*). Pas pour une carte
prise sur le téléphone de quelqu'un, ni pour une carte déjà remboursée, ni en
partie. Sous chaque remboursement carte de la page de commande,
`refund_control_render()` affiche la transaction SumUp et, pour un remboursement
que SumUp a refusé ou qu'il n'a pas encore accepté, sa réponse. Ce second cas,
et un paiement rendu depuis SumUp lui-même, sont ceux de
[reconcile.py](../pretix_openpos/reconcile.py) (§5quinquies, *SumUp et pretix
mis d'accord*).

### 2.3 Un profil de sécurité pour les devices

[security.py](../pretix_openpos/security.py) déclare `OpenPosSecurityProfile`, une
liste blanche d'endpoints. Un token de device vit dans le navigateur d'une
tablette posée sur un comptoir : il faut partir du principe qu'il fuitera. Le
profil par défaut de pretix accorde lecture/écriture sur *toutes* les commandes
de tous les événements visibles ; celui-ci réduit à :

- le cycle de vie du device (`initialize` implicite, `info`, `update`, `roll`,
  `revoke`, `eventselection`) ;
- la lecture des événements (nom, devise) ;
- les dix-huit endpoints Open POS du §8, caisse espèces et état de l'appareil
  compris ;
- `checkinrpc.redeem` et `checkinrpc.search` pour le scan à la porte — la
  recherche seulement avec un terme d'au moins trois caractères (§5).

La recherche a sa règle à elle parce que pretix n'impose son minimum de trois
caractères qu'à qui ne peut pas lire toutes les commandes des listes demandées,
et qu'un device le peut toujours sur les événements auxquels il a accès. Sans
terme, pretix lui répondait donc avec **tous** les billets de ces listes : noms,
e-mails et secrets — un secret *est* un billet —, pour chaque événement que le
device voit, les anciens compris. Le profil refuse (403, le refus de pretix
lui-même) toute recherche dont un terme compte moins de trois caractères hors
espaces. Le profil pretixSCAN de pretix n'est pas concerné.

### 2.4 Le journal

[models.py](../pretix_openpos/models.py).

Le plugin ne tient **aucun prix**. Un produit vaut ce que pretix dit qu'il vaut,
à la porte comme dans la boutique. Le plugin a porté pendant un temps une table
de prix à lui, un tarif guichet par produit, et c'est précisément ce qui rendait
la recette illisible : un même produit, deux prix, et rien sur une ligne vendue
pour dire lequel avait été facturé. Vendre plus cher à la porte est désormais un
*produit*, limité au canal `openpos` et tarifé dans pretix comme les autres — ce
qui fait que la recette d'un produit est la recette d'un produit, quel que soit
le poste qui l’a encaissé. Voir §3.2 pour la mise en place.

**`PosSale`** — le journal, en ajout seul. Une ligne par vente, jamais modifiée,
jamais supprimée : `save()` sur une ligne existante et `delete()` lèvent une
`ValueError`. Chaque ligne porte :

| Champ | Rôle |
|---|---|
| `seq` | Compteur sans trou, par événement, à partir de 1 |
| `device`, `device_serial`, `device_name` | La caisse. Dénormalisé pour survivre à la suppression du device |
| `cashier` | Étiquette libre saisie dans l'app, pour distinguer deux bénévoles sur une même tablette ; sur une ligne écrite par le back-office, le compte pretix ou le jeton d'API qui a agi |
| `order`, `order_code` | La commande pretix. Dénormalisé : les commandes de test sont purgeables |
| `testmode` | Écrit à la création, pas déduit après coup (voir §6.4) |
| `positions` | Instantané JSON de ce qui a été vendu, lisible même si le produit est renommé ou supprimé |
| `idempotency_key` | Unique par événement |
| `kind` | `sale`, `cancellation`, `deposit_refund` (consigne rendue, §5quater) ou `reactivation` (§5bis) : une annulation est une ligne neuve, jamais une modification |
| `cancels_seq` | Pour une annulation, le `seq` de la ligne qu'elle contrepasse ; pour une réactivation, celui de l'annulation qu'elle défait |
| `reason` | Le motif saisi par l'opérateur, pour qui lira le journal plus tard |
| `previous_hash`, `hash`, `hash_version` | La chaîne d'intégrité |

Deux modèles de réglage s'y ajoutent, chacun décrit là où il sert :
**`PosDevice`** dit à quoi sert un appareil (§2.7) et **`PosCategory`** dit
quel poste vend une catégorie (§2.7bis). La caisse espèces en ajoute trois —
**`PosDrawer`** (un tiroir réel), **`PosDrawerSession`** (une ouverture, du fond
de caisse à la fermeture) et **`PosDrawerEntry`** (le journal du tiroir, chaîné
lui aussi) — décrits au §5septies. Une vente porte l'ouverture de caisse dans
laquelle son argent est entré, dans le champ `drawer_session`.

### 2.5 Dix écrans de back-office

[views.py](../pretix_openpos/views.py), [arrivals.py](../pretix_openpos/arrivals.py),
[devices.py](../pretix_openpos/devices.py),
[sumup_views.py](../pretix_openpos/sumup_views.py),
[drawer_views.py](../pretix_openpos/drawer_views.py) et
[association_views.py](../pretix_openpos/association_views.py), montés par
[urls.py](../pretix_openpos/urls.py).

| URL | Écran | Permission exigée |
|---|---|---|
| `/control/event/<org>/<ev>/openpos/` | Réglages (liste de contrôle d'accès) | `event.settings.general:write` |
| `…/openpos/categories/` | Qui vend quoi : la catégorie réservée au bar ou à la porte | `event.items:write` |
| `…/openpos/sales/` | Journal des ventes + recette par caisse et par produit | `event.orders:read` |
| `…/openpos/invoices/` | Factures par association : qui facture quoi, la numérotation propre de l'événement, et les factures de chaque association avec leur liste et leurs PDF (§5octies) | `event.orders:read` ; dire qui facture la billetterie en ligne, `event.settings.invoicing:write` |
| `…/openpos/arrivals/` | Arrivées de la soirée : entrés, pas venus, arrivées par quart d'heure, scans par appareil, refus par motif | `event.orders:read` |
| `/control/organizer/<org>/openpos/arrivals/` | Arrivées : une ligne par soirée, et l'heure d'arrivée sur toutes les soirées passées | `event.orders:read` sur ≥ 1 événement |
| `/control/organizer/<org>/openpos/devices/` | Appareils de caisse : rôle, lecteur et caisse espèces de chacun, dernier contact, ventes pas encore envoyées | `organizer.devices:write` |
| `/control/organizer/<org>/openpos/sumup/` | Lecteurs de carte : le compte SumUp et ses lecteurs | `organizer.settings.general:write` |
| `/control/organizer/<org>/openpos/drawers/` | Caisses espèces : les tiroirs, l'historique de chacun et le rapport de chaque soirée (§5septies) | `organizer.devices:write` ; en lecture, `event.orders:read` sur **tous** les événements |
| `/control/organizer/<org>/openpos/associations/` | Associations : celles qui partagent les soirées, la fiche de chacune (`…/associations/<n>/`, `…/associations/new/`) et qui facture les cartes et les espèces de chaque tiroir (§5octies) | `organizer.settings.general:write` |

La page Ventes porte aussi une action, `…/openpos/sales/catch-up/` (POST,
`event.orders:write`), qui écrit au journal les annulations que pretix a faites
sans lui (§5bis).

Les cinq derniers sont au niveau *organisateur*, et pas par événement : une
caisse est appairée une fois, un lecteur et un tiroir appartiennent à
l'association, les associations qui partagent les soirées sont les mêmes d'un
événement à l'autre, et « à quelle heure les gens arrivent-ils ? » est une
question qui porte sur toutes les soirées passées — chacune ayant en plus sa
page à elle.
Les appareils et les tiroirs sont gardés par la permission des devices de
pretix — qui peut appairer une caisse peut dire à quoi elle sert. Les lecteurs
de carte, eux, demandent le droit de modifier les réglages de l'organisateur,
celui de sa page de réglages dans pretix : l'écran tient la clé d'API SumUp et
le code marchand, c'est-à-dire le compte de paiement de l'association, et y
appairer, libérer ou oublier un lecteur agit sur ce compte. Jusqu'à la 0.24.2,
il suffisait de pouvoir modifier les appareils. Le lien vers cet écran, depuis
le menu comme depuis *Appareils de caisse*, n'apparaît qu'à qui peut l'ouvrir.

Neuf d'entre eux ont leur entrée dans le menu latéral de pretix : *Qui vend
quoi*, *Ventes*, *Factures par association* et *Arrivées* sous **Open POS** dans celui de
l'événement, les cinq écrans d'organisateur dans celui de l'organisateur. Un lien n'y apparaît
qu'à qui a la permission de l'écran derrière lui, et le menu **Open POS**
n'apparaît pas du tout à qui ne peut en ouvrir aucun. Le huitième, *Réglages*,
reste sur la carte du plugin, sous *Paramètres → Plugins*.

Les deux écrans Arrivées sont strictement en lecture, et lisent le calcul de
l'écran de porte ([attendance.py](../pretix_openpos/attendance.py)) : une soirée
ne peut pas avoir deux réponses.

- **Celui de l'événement** dit la soirée à qui la relit. En tuiles : les
  *entrés* sur les billets attendus, les *pas venus* (*pas encore arrivés* tant
  que la soirée dure), le *quart d'heure de plus forte affluence*, les *refusés*
  avec leur premier motif, et *sur place* dès qu'une sortie est scannée — avec
  le moment où la salle a été la plus pleine. Puis, nuit par nuit (de 6 h à
  6 h, comme la recette), les arrivées par quart d'heure — par demi-heure au-delà
  de douze heures d'ouverture —, empilées *prévente* / *vendus sur place* quand
  il y a des deux, avec leur tableau et leur cumul ; le détail par produit ; les
  scans par appareil (admis, refusés, hors ligne), chaque appareil menant à
  son historique dans pretix ; les refus par motif, dans les mots de pretix, qui
  mènent aux check-ins filtrés sur ce motif. Une *arrivée* est le premier
  passage d'un billet d'admission sur la liste : un billet ressorti puis rentré
  n'arrive qu'une fois, si bien que les arrivées d'une soirée font exactement
  ses *entrés*, et que les refus par motif font exactement la colonne *refusés*
  des téléphones. Un billet vendu en caisse arrive au moment de sa vente,
  puisque c'est la caisse qui fait entrer son acheteur ; il compte parmi les
  vendus sur place, sans être un scan. Dans une série, la page montre une date
  — celle qu'on choisit, sinon celle de ce soir — et la liste celle qu'on
  choisit, sinon celle de la caisse. Elle compte les billets comme pretix et la
  porte les comptent, check-ins automatiques et mode test compris.
- **Celui de l'organisateur** commence par une ligne par soirée commencée —
  chaque événement, et chaque date d'une série —, la plus récente en haut, avec
  ses entrés, ses attendus, ses ventes sur place et son quart d'heure de pointe,
  qui mène à la page de la soirée. Une soirée finie garde ses chiffres un quart
  d'heure en cache ; une soirée en cours est recomptée à chaque affichage.
  Suit l'histogramme des scans d'entrée réussis par heure locale de l'événement
  sur toutes les soirées passées, le pic et le creux. Les check-ins
  automatiques, les commandes en mode test, les scans refusés et les scans de
  sortie n'y comptent pas : cet histogramme mesure des personnes qui franchissent
  une porte. Une équipe limitée à certains événements ne voit que ces
  événements-là.

Les graphiques sont des SVG rendus côté serveur, stylés par une feuille
statique — la CSP du back-office interdit les styles inline, et un `<style>`
bloqué rend chaque rectangle SVG noir par défaut. Leurs coordonnées arrivent au
gabarit déjà écrites : en français, Django écrirait `507,8`, qu'un attribut SVG
lit comme deux nombres.

### 2.6 L'app elle-même

[pwa.py](../pretix_openpos/pwa.py) sert trois choses sous `/openpos/` plutôt que
depuis `/static/` :

- **`/openpos/`** — la coquille HTML, URL stable, marque-page-able, installable.
  Volontairement non authentifiée : le bundle ne contient aucun secret.
- **`/openpos/manifest.webmanifest`** — pour que `start_url` et `scope` pointent
  sur cette URL.
- **`/openpos/sw.js`** — un service worker ne peut contrôler que les URL situées
  à son niveau ou en dessous. Servi depuis `/static/…`, il ne pourrait jamais
  contrôler `/openpos/`. Servi avec `no-cache` : un worker périmé est la façon
  classique de rester bloqué sur un vieux build. Un CDN placé devant pretix peut
  réécrire cet en-tête — Cloudflare, par exemple, impose un `max-age` de 12 h et
  garde le fichier en cache de bordure : après un déploiement qui touche `sw.js`,
  purger ce chemin.

  Le worker garde la coquille et le bundle, rien d'autre — jamais l'API. La
  caisse s'ouvre sur cette copie quand le réseau manque, quand le serveur répond
  par une erreur 5xx (un proxy devant un pretix qui redémarre) et quand il ne
  répond pas en **4 s** ; sinon, c'est la page du serveur qui s'affiche, et elle
  est gardée pour la fois suivante. Une coquille n'est gardée qu'une fois tous
  les fichiers qu'elle nomme en cache — script et feuille de style
  obligatoirement, les icônes si possible —, et une page qui ne charge aucun
  bundle (page de maintenance, portail d'authentification) n'est jamais gardée.
  Les fichiers du bundle qu'elle ne nomme plus, ceux des versions précédentes,
  sont effacés.

**Une nouvelle version.** Chaque appareil compare la version du serveur à celle
de son propre JavaScript à chaque relecture de la configuration — toutes les
60 s au repos, et au retour au premier plan. Quand elles diffèrent, la barre
« Nouvelle version — recharger » s'affiche entre deux clients ; à la porte, sur
le scanner lui-même. Une porte ne lisait auparavant la version qu'à
l'ouverture, et le scanner couvrait la barre : chaque téléphone de porte devait
être fermé et rouvert à la main après une mise en production.

Sans personne pour appuyer, l'appareil **se met à jour seul quand on le laisse
tranquille** : à la porte, **20 s** sans billet présenté, sans verdict à
l'écran ni panneau ouvert ; à la caisse, **une minute** panier vide, sans
avoir, paiement, lecteur, panneau ouvert, envoi ou chargement en cours. Chaque
toucher relance l'attente, et jamais sans réseau. Un appui sur la barre à la
porte pendant qu'un billet est chez pretix attend son verdict : recharger sous
ce billet ferait répondre « déjà utilisé » à l'essai suivant de l'invité.

La mise à jour ne jette plus rien. Le service worker télécharge la nouvelle
coquille et tous les fichiers qu'elle nomme, ne remplace l'ancienne qu'une fois
tout en place, et la page ne se recharge qu'ensuite. Si le téléchargement
échoue, rien ne change : la barre dit « La nouvelle version n'a pas pu être
téléchargée — toucher pour réessayer », et l'appareil réessaie seul cinq
minutes plus tard. La barre vidait auparavant tous les caches avant de
recharger ; un wifi qui lâchait à ce moment laissait une caisse incapable de
s'ouvrir, faute d'une copie de l'app.

Le rechargement ne perd rien de ce qui compte : la file, le panier et son avoir,
l'appairage, le rôle (relu, ou repris de la configuration gardée), la liste
choisie à la porte (§5) et l'écran — un appareil qui fait les deux revient sur
le scanner s'il y était. Une version pour laquelle l'appareil s'est déjà
rechargé sans l'obtenir (un serveur qui annonce une version que le bundle servi
ne porte pas) n'est plus proposée.

### 2.7 Un rôle par appareil

La même app tourne au bar et à la porte, mais ce ne sont pas le même poste. Un
appareil peut donc se voir attribuer un **rôle**, dans *Open POS → Appareils de
caisse*, au niveau de l'organisateur — là où pretix garde ses devices, parce
qu'une caisse est appairée une fois et vend pour l'événement du soir.

| Rôle | Écran d'accueil | Ce qu'il peut faire |
|---|---|---|
| *Non attribué* | la grille | les deux, comme avant ce réglage |
| **Caisse** | la grille | vendre, encaisser ; pas de bouton porte, ni la liste des billets |
| **Porte** | le scanner | scanner, et *Vendre* pour un billet sur place |

Un appareil sans rôle se comporte exactement comme avant : la grille, avec la
porte à un doigt. C'est ce qui fait que déployer ce découpage ne change rien
tant que personne n'a choisi — y compris en pleine soirée.

Le rôle est stocké côté serveur ([models.py](../pretix_openpos/models.py),
`PosDevice`), et pas dans l'app, et ce n'est pas un détail d'implémentation.
C'est ce qui rend tenable la règle ci-dessous : une app est une page dans un
navigateur, sur une tablette posée sur un comptoir. Elle peut être périmée —
une caisse restée ouverte pendant le déploiement l'est par construction — ou
simplement modifiée. Une règle qu'elle s'appliquerait à elle-même ne serait pas
une règle.

**Une caisse à qui un lecteur de carte est attribué ne peut pas encaisser en
carte sans ce lecteur.** Le champ `sumup_reader_id` porte cette attribution ;
dès qu'il est rempli, `/checkout/` refuse tout `payment_type: "card"` avec le
code `terminal_required`, et l'app affiche le refus plutôt que de laisser
valider. Le refus vaut aussi pour une vente rejouée depuis la file hors ligne,
seul endroit de cet endpoint où une vente déjà payée est refusée : un paiement
lecteur passe par le cloud de SumUp, donc une caisse sans réseau n'a pas pu en
démarrer un, et enregistrer celui-là reviendrait à écrire un paiement carte que
personne ne peut retrouver.

Le lecteur s'attribue sur ce même écran, dans la colonne *Lecteur de carte*, et
seulement à une caisse : un lecteur appartient à un poste, et une porte encaisse
la carte sur le téléphone de quelqu'un. Deux caisses ne peuvent pas se partager
un lecteur non plus — les deux règles sont vérifiées à l'enregistrement, pas
suggérées. La liste déroulante est remplie depuis le compte SumUp de
l'organisateur ; le §5quinquies décrit ce qui se passe ensuite.

**Aucun appareil ne reçoit la liste des billets.** Jusqu'à la 0.29, la porte
téléchargeait une liste embarquée (`offline/`) pour scanner sans réseau : le
secret de chaque billet, et un secret est un billet. Depuis la 0.30, la porte ne
répond plus à un billet sans pretix (§5ter) : l'endpoint n'existe plus, quel que
soit le rôle de l'appareil, et l'app efface au démarrage la copie qu'une version
d'avant avait gardée.

La même page dit, sous le nom de chaque appareil, **quand il a parlé au
serveur pour la dernière fois** — « Dernier contact il y a 3 minutes » et
l'heure —, noté à chaque appel authentifié à un endpoint Open POS, au plus une
fois par minute. pretix ne garde d'un device que sa création et son appairage :
une tablette muette depuis 21 h 14 et une autre qui vient de vendre une tournée
s'y ressemblaient. Et, quand la caisse l'a signalé, les ventes qu'elle garde
sans avoir pu les envoyer (§5septies).

### 2.7bis Ce qu'un appareil a le droit de vendre

Le rôle dit sur quel écran un appareil s'ouvre. Il ne disait rien, jusqu'ici, de
ce qu'il pouvait vendre : un bénévole à la porte qui sort d'un scan et passe sur
*Vendre* tombait sur toute la grille, la bière une ligne sous l'entrée.

Une **catégorie de produits** peut donc être réservée à un poste, dans
*Open POS → Qui vend quoi*, par événement.

| Réservée à | Ce que ça fait |
|---|---|
| *Toutes les caisses* | rien : c'est l'état de départ de toute catégorie |
| **La caisse du bar seulement** | un appareil de rôle *porte* ne la voit plus et ne peut plus la vendre |
| **La porte seulement** | l'inverse |

Le réglage est porté par la **catégorie**, pas par l'appareil, et c'est le fond
du choix. Un appareil est appairé une fois pour toutes, une catégorie appartient
à un événement : une liste de catégories rangée sur l'appareil nommerait des
lignes que l'événement suivant n'a pas, et la lecture honnête de « aucune de ces
catégories n'existe ici » est « rien n'est réservé ». La restriction s'éteindrait
donc toute seule à l'événement suivant, sans qu'aucun écran ne le dise. Accrochée
à la catégorie, elle ne s'éteint que là où quelqu'un n'a effectivement rien dit.
En prime, c'est une réponse par catégorie au lieu d'une par appareil : une
tablette prêtée à la porte à neuf heures reçoit un rôle, et le catalogue suit.

Deux défauts, tous les deux dans le même sens — ne rien casser tant que personne
n'a rien demandé :

- **Un appareil sans rôle vend tout**, quoi qu'on réserve. C'est le cas de tout
  appareil appairé avant que les rôles existent, et lui retirer des produits sur
  la foi d'un rôle que personne ne lui a donné serait une régression le jour du
  déploiement, sans qu'aucun écran ait changé.
- **Un produit sans catégorie reste sur toutes les caisses.** Il n'y a pas de
  ligne pour le réserver. L'écran le dit à l'endroit où on s'en apercevrait
  autrement : « j'ai tout réservé et la porte montre encore les T-shirts ».

Comme pour le lecteur de carte, c'est le **serveur** qui refuse, pas la grille.
La grille plus courte est la moitié polie de la règle et c'est elle qui évite
l'erreur ; `/checkout/` refuse la même ligne avec le code `category_not_sold` et
un message qui nomme la catégorie. Une app périmée ou modifiée ne gagne donc
rien à envoyer le panier quand même.

**Sauf une vente déjà payée.** Une vente rejouée depuis la file hors ligne est
enregistrée, pas refusée, et c'est le contraire de ce que fait le lecteur de
carte au même endroit. La différence est ce que coûtent les deux refus. Un
paiement lecteur ne peut pas avoir eu lieu hors réseau, donc l'accepter
reviendrait à écrire un paiement carte que personne ne peut retrouver. Ici
l'argent est dans le tiroir de toute façon : refuser le laisserait là sans
aucune trace, ce qui est exactement l'état que ce journal existe pour éviter. Et
la lecture ordinaire du cas est ennuyeuse — une tablette qui a vendu des bières
avant qu'on lui donne le rôle *porte*, et qui rejoue après.

La vente est donc écrite, **marquée et dite** :

- la ligne de journal porte `outside_role: true`, qui survit à la catégorie
  rendue libre la semaine suivante ;
- la réponse de `/checkout/` porte `off_role` ;
- l'historique de la commande reçoit une entrée
  `pretix_openpos.order.off_role` qui nomme la caisse, le produit et la
  catégorie — c'est la seule que quelqu'un lira.

Les deux boutons qui ne sont pas des produits suivent la catégorie de leur
produit comme les autres : une porte qui ne vend que des billets ne se voit plus
proposer *Consigne rendue*. Offrir le bouton puis refuser la vente mettrait un
bénévole devant un refus avec un client en face, ce qui est pire que de ne pas
l'offrir.

---

## 3. Mise en service (pas à pas)

### 3.1 Installer le plugin

```bash
pip install "pretix-openpos @ git+https://github.com/clabeuhtegrite/pretix-openpos"
python -m pretix migrate
python -m pretix rebuild
```

Le paquet n'est pas sur PyPI, donc l'installation se fait depuis le dépôt.
Épingler un commit (`…pretix-openpos@<sha>`) si on préfère ne pas suivre `main`.

En Docker/Kubernetes, [`deploy/Dockerfile`](../deploy/Dockerfile) intègre le plugin
à l'image officielle :

```bash
docker build --platform linux/amd64 -f deploy/Dockerfile -t registry/pretix-openpos:0.26.0 .
```

Le bundle PWA est généré, pas versionné : l'image le construit elle-même depuis
l'arbre qu'on lui donne, puis `pretix rebuild` le collecte. Rien à compiler à la
main avant. La CI et la publication vérifient qu'il est bien dans l'image
(`app.js`) et qu'il porte la même version que le plugin.

Depuis 0.29.0, l'image porte aussi le greffon
[pretix-oidc](https://github.com/thegcat/pretix-oidc), épinglé dans
[`deploy/requirements.txt`](../deploy/requirements.txt) : il permet de se
connecter au back-office par un fournisseur OpenID Connect. Il reste inerte tant
que `pretix.cfg` ne nomme pas son backend ; le README dit comment l'allumer et ce
qu'il faut savoir avant (« Logging in through OpenID Connect »). Ses paquets
s'installent sous contrainte de ceux de l'image de base : ils en ajoutent, n'en
déplacent aucun. La CI l'allume dans l'image construite, face à un fournisseur
qui n'existe pas, et vérifie l'adresse où mènerait le bouton de connexion
([`deploy/check_oidc.py`](../deploy/check_oidc.py)).

Un piège :

- **`--platform linux/amd64` sur un Mac Apple Silicon.** Une image arm64 se
  construit, se pousse, passe tous les contrôles de manifeste, puis se fait
  refuser par le kubelet au moment du pull sur un nœud amd64.

### 3.1bis Revenir à la version précédente

Une mise à jour qui tourne mal se défait comme elle s'est faite : en déployant
l'image d'avant. Rien d'autre — ni `migrate` à la main, ni retour arrière de la
base.

**Quelle image.** Chaque publication par
[`publish-image.yml`](../.github/workflows/publish-image.yml) pose deux tags :
`<version>-pretix<base>` (`0.24.1-pretix2026.7`, par exemple), immuable, et le
canal `pretix<base>`, qui suit la dernière publication — c'est-à-dire justement
celle qu'on veut quitter. On épingle donc l'image précédente **par son digest**.
Il figure dans le résumé de l'exécution qui l'a publiée, dans l'historique du
manifeste de déploiement s'il est versionné (c'est le digest d'avant), et le
registre le redonne :

```bash
docker buildx imagetools inspect ghcr.io/<propriétaire>/pretix-openpos:0.24.1-pretix2026.7 --format '{{.Manifest.Digest}}'
```

C'est un déploiement comme un autre, avec la précaution de tout déploiement :
si les nœuds tirent l'image d'un miroir, vérifier qu'il a bien ce digest avant
de l'épingler. Avec `strategy: Recreate`, le pod en service est arrêté avant
que le suivant ne tire son image, et un digest absent du miroir, c'est la
billetterie coupée.

**Au démarrage.** L'image officielle de pretix lance `migrate` à chaque
démarrage, et ce `migrate`-là n'a rien à faire : Django ne tient compte que des
migrations qu'il trouve sur le disque, et celles qu'une version plus récente a
appliquées sont ignorées, sans erreur. Leurs colonnes restent dans la base, la
version remise en place ne les lit pas, et le jour où l'on revient à la plus
récente, rien n'est à rejouer ni n'a été perdu. Les caisses ouvertes voient que
le serveur n'a plus leur version et proposent « Nouvelle version — recharger »
entre deux clients, comme après une mise à jour : recharger leur rend le
JavaScript de la version remise en place (derrière un CDN qui garde `sw.js` en
cache, purger `/openpos/sw.js`, §2.6). Ce qui recule, ce sont les écrans et les
règles : la version remise en place affiche et calcule ce qu'elle savait
afficher et calculer.

**Jusqu'où.** C'est sûr tant qu'on reste **sur la même base pretix, et à 0.21.1
ou au-dessus**. Plus loin, c'est ce que la base a gardé des versions plus
récentes qui l'interdit :

- **Une autre base pretix : non, sauf à l'avoir vérifié.** Changer de
  `-pretix<base>`, c'est aussi ramener pretix lui-même en arrière, et rien ne
  garantit que ses migrations se laissent enjamber à rebours. Une mise à jour
  qui a changé de base ne se défait donc pas avec une image, mais en restaurant
  la base d'avant elle — ventes faites depuis comprises. C'est une raison de ne
  pas en faire une la veille d'une soirée. 0.28.0, la première construite sur
  pretix 2026.8 (canal `pretix2026.8`), est dans ce cas : pretix y applique au
  démarrage cinq migrations à lui (`0307` à `0311`), dont une colonne
  obligatoire sur les questions que la 2026.7 ne sait pas remplir. Revenir de
  0.28.0 à 0.27.x, c'est donc restaurer la base. 0.30.0, sur pretix 2026.9
  (canal `pretix2026.9`), fait exception : pretix n'y apporte qu'une migration,
  `sendmail.0013`, qui ne touche à aucune colonne — elle active le plugin
  d'e-mails programmés sur les événements qui en ont encore à envoyer, puisque
  la 2026.9 n'envoie plus ceux d'un plugin désactivé. Revenir de 0.30.0 à
  0.29.0 est donc un changement d'image : essayé sur une base migrée par la
  2026.9.0 puis rouverte par la 2026.8.1, qui n'a rien à appliquer et démarre
  sans erreur. Le plugin d'e-mails reste activé là où la migration l'a mis.
  0.32.0, sur pretix 2026.10 (canal `pretix2026.10`), n'en apporte aucune : la
  2026.9.5 et la 2026.10.2 ont les mêmes migrations, celles des paquets
  embarqués comprises (sources publiées sur PyPI comparées le 2026-12-27).
  Revenir de 0.32.0 à 0.31.3 est donc aussi un changement d'image : essayé sur
  une base PostgreSQL qui avait vendu sous la 2026.9.5, reprise par la
  2026.10.2, qui y a vendu à son tour, puis rouverte par la 2026.9.5, qui vend
  toujours et trouve le journal juste.
- **Un correctif de pretix sur la même base : oui, s'il n'a pas de
  migration.** Le canal `pretix2026.7` suit les correctifs de pretix 2026.7 :
  0.27.1 est construite sur la 2026.7.1, les versions d'avant sur la 2026.7.0.
  Revenir à une image d'avant un correctif ramène donc pretix au correctif
  précédent. La 2026.7.1 n'ajoute aucune migration, ce retour-là est sans
  risque ; un correctif qui en ajouterait une se traite comme un changement de
  base. Même chose sur le canal `pretix2026.9` : 0.31.3 est construite sur la
  2026.9.5, 0.31.2 sur la 2026.9.4, 0.31.1 sur la 2026.9.3, 0.30.0 à 0.31.0
  sur la 2026.9.0, et les 2026.9.1 à 2026.9.5 n'ajoutent aucune migration
  (sources publiées sur PyPI comparées le 2026-11-24, puis le 2026-12-18 pour
  la 2026.9.4 et le 2026-12-20 pour la 2026.9.5) : revenir de 0.31.3 à 0.31.2,
  0.31.1 ou 0.31.0 est sans risque.
- **Sous 0.21.0, le journal a l'air falsifié.** Depuis 0.21.0, chaque ligne du
  journal est hachée en version 5, qui ajoute l'ouverture de caisse à la charge
  hachée (§6.4). Une version plus ancienne ne connaît pas cette forme : elle
  rehache ces lignes sous la dernière qu'elle connaît, ne retombe pas sur le
  hash enregistré, et son `openpos_verify_journal` désigne la première ligne
  écrite depuis 0.21.0 comme la première qui ne tombe plus juste, puis sort en
  erreur ; l'écran *Ventes* fait de même dès qu'il refait un parcours complet.
  Le journal, lui, n'a rien : revenu à une version récente, il se vérifie de
  bout en bout, lignes écrites entre-temps comprises. Mais un audit en cron
  sonne, et rien ne distingue cette alarme d'une vraie. Les caisses espèces
  disparaissent avec (migration `0010`) : un appareil rattaché à un tiroir
  encaisse alors sans qu'il soit ouvert, et ces espèces n'entrent dans aucun
  rapport de fermeture.
- **Sous 0.17.0, plus de paiement sur le lecteur.** La migration `0009` a
  ajouté aux paiements lecteur une colonne obligatoire, sans valeur par défaut
  dans la base. Une version plus ancienne ne la remplit pas, la base refuse la
  ligne, et chaque paiement carte sur le lecteur échoue.
- **0.21.0 plutôt que 0.21.1** ne coûte que l'archivage des caisses espèces
  (migration `0011`) : une caisse archivée redevient proposée comme les autres.
- **Sous 0.29.0, plus de connexion par OpenID Connect.** 0.29.0 ajoute à
  l'image le greffon pretix-oidc (§3.1), et avec lui deux migrations à lui : une
  table de règles d'attribution d'équipe, que la version d'avant ignore. Revenir
  en dessous est sûr à deux conditions. Remettre en même temps un `pretix.cfg`
  qui ne nomme plus son backend : sinon la page de connexion tombe pour tout le
  monde, comptes à mot de passe compris. Et ne pas supprimer d'ici là une équipe
  visée par l'une de ces règles : sans le greffon, Django ne sait plus effacer la
  règle avec l'équipe, et la base refuse la suppression. Les comptes créés par le
  fournisseur restent, sans pouvoir se connecter jusqu'au retour de 0.29.0.
- **Sous 0.30.0, la porte scanne de nouveau hors ligne.** L'app d'avant
  recharge la liste embarquée dès l'appairage et, quand pretix ne répond pas,
  répond elle-même et garde le scan pour plus tard (§5ter) : ce que 0.30.0 a
  retiré parce que des scans s'y perdaient.

**Ce qui rend une migration franchissable à rebours.** Qu'elle ne fasse
qu'ajouter, et que ce qu'elle ajoute puisse rester vide. La version d'avant
écrit ses lignes sans connaître les nouvelles colonnes, qui doivent donc
accepter d'être laissées vides (`null=True`) ou avoir une valeur par défaut
dans la base elle-même (`db_default`). Une valeur par défaut côté Python ne
suffit pas : Django la retire de la base une fois la colonne créée, et c'est
exactement ce qui rend `0009` infranchissable. La migration `0012`, qui ajoute
des réglages aux appareils de caisse, n'ajoute que des colonnes qui acceptent
d'être vides : on revient par-dessus sans risque, et les réglages faits avec la
version récente sont toujours là quand on y revient. La migration `0013`, celle
des associations (§5octies), est du même genre : une table, et une colonne du
tiroir qui accepte d'être vide. La `0014`, celle de leurs factures, aussi : une
table, et des colonnes de la fiche qui gardent leur valeur vide dans la base.

### 3.2 Configurer l'événement

1. **Activer le plugin** — *Paramètres → Plugins → Open POS*.
2. **Rendre les produits vendables au guichet** — sur chaque produit, sous
   *Disponibilité*, cocher le canal **Open POS**. Un produit qui n'existe *que*
   sur place se crée en ne cochant que ce canal.
3. **Tarifer les produits** — dans pretix, sur le produit lui-même. La caisse
   facture ce prix-là, sans exception. Pour vendre plus cher à la porte qu'en
   prévente, créer un **produit à part** coché sur le seul canal Open POS
   (« Entrée sur place », par exemple) plutôt que de chercher un second prix :
   la recette reste lisible, un nom valant un prix.

   > **En venant d'une version antérieure à la 0.15.** Le plugin tenait jusque-là
   > un second prix par produit, dans un écran *Prix sur place* qui n'existe plus.
   > La migration `0008` supprime ces lignes, et rien ne peut les ramener : là où
   > un tarif sur place différait du prix pretix, le prix facturé à la caisse
   > change au redémarrage. Avant de les effacer, la migration les écrit dans
   > **l'historique de l'événement** (*Historique*, une entrée par événement, à la
   > date de la mise à jour), qui nomme les produits ayant changé de prix et
   > compte les autres. C'est la seule copie qui survit à la mise à jour, et c'est
   > le premier endroit à regarder après avoir déployé cette version.

4. **Choisir la liste de contrôle d'accès** — *Open POS → Réglages*, dans le
   menu *Paramètres* de la carte du plugin, sur la page de l'étape 1 : le menu
   **Open POS** de la barre latérale ne mène qu'aux deux autres écrans de
   l'événement. Les billets vendus sont pointés sur cette liste immédiatement.
   Laisser vide pour vendre sans pointer.
5. **Boutons supplémentaires** — *Open POS → Réglages*, section du bas. Les deux
   sont éteints tant qu'aucun produit ne leur est affecté :
   - **Produit pour les ventes libres** : active le bouton *Montant libre*, où
     le caissier saisit un montant et un motif. Créez un produit « Divers » à
     0 €, avec un quota (illimité) et le canal Open POS.
   - **Produit de consigne** : active le bouton *Retour consigne*. La consigne
     elle-même se vend comme n'importe quel produit ; ce réglage n'ajoute que le
     retour. Voir §5quater.

   Remettre un de ces menus sur « aucun » éteint la fonction, et c'est tout.
   Jusqu'à la 0.17.0, enregistrer la page avec un menu sur « aucun » empêchait
   la caisse de s'ouvrir : le réglage était relu comme un nombre.

6. **Réserver les catégories, si besoin** — *Open POS → Qui vend quoi*. Facultatif
   et sans effet tant qu'on n'y touche pas : chaque catégorie part sur *toutes les
   caisses*. Réserver *Bar* à la caisse et *Entrées* à la porte est la mise en
   place courante ; elle ne prend effet que sur les appareils à qui un rôle a été
   donné (§3.3 et §2.7bis).

**Copier une soirée.** Un événement créé en copiant un autre (*Copier la
configuration depuis…* dans l'assistant de pretix) reprend la configuration
Open POS, pointée sur **ses propres** liste et produits : la liste de contrôle
d'accès, les produits montant libre et consigne, et *Qui vend quoi*. pretix
recopie les réglages tels quels puis laisse chaque plugin remettre ses
références d'aplomb (signal `event_copy_data`), ce qu'Open POS ne faisait pas
avant la 0.17.0 : la copie gardait les numéros de l'ancien événement, et la
soirée copiée ne pointait plus les billets vendus, perdait ses deux boutons et
revendait la bière à la porte, sans rien qui le dise. Un événement copié avec
une version antérieure se répare en rechoisissant la liste et les deux produits
dans *Open POS → Réglages* et en refaisant *Qui vend quoi*.

### 3.3 Créer une caisse

Sous *Organisateur → Devices → Créer* :

- lui donner accès aux seuls événements qu'elle sert — pas à tout
  l'organisateur ;
- choisir le profil de sécurité **Open POS** ;
- pretix affiche un QR d'appairage et le code en texte.

Pourquoi pas tout l'organisateur : pour chaque événement auquel il a accès, un
device atteint la recherche par nom, avec les noms et les e-mails des
acheteurs. Son token
vit dans le navigateur d'une tablette posée sur un comptoir, et il faut partir
du principe qu'il fuitera (§2.3) : chaque événement de plus est une liste
d'invités de plus qu'il ouvre, et « tout l'organisateur » y ajoute les soirées
passées comme celles qui ne sont pas encore créées. L'événement suivant
s'ajoute le moment venu, sous *Appareils → cet appareil*, sans réappairer.

Un device peut vendre pour plusieurs événements : tout événement auquel il a accès
et où le plugin est activé se choisit dans *Réglages → Événement* de l'app, que
sa boutique soit en ligne ou non, et changer d'événement ne demande pas de
réappairer. Le champ est toujours affiché : avec un seul événement, il le nomme
et dit où en ouvrir d'autres (*Appareils → cet appareil*) ; un événement que
l'appareil atteint mais où Open POS n'est pas activé y est nommé, avec l'endroit
où l'activer, au lieu d'être passé sous silence. Changer d'événement vide le
panier, et demande d'abord confirmation si ce panier porte un avoir.

Puis, sous *Organisateur → Open POS → Appareils de caisse*, dire à quoi sert cet
appareil : **Caisse** pour le bar, **Porte** pour l'entrée. Laisser *non
attribué* est un choix valable et c'est l'état par défaut — l'appareil fait
alors les deux, comme avant l'existence de ce réglage. Voir le §2.7.

Si cette caisse a un lecteur de carte, c'est aussi ici qu'on le lui donne, une
fois le compte SumUp renseigné sous *Open POS → Lecteurs de carte*. Voir le
§5quinquies.

### 3.4 Installer la caisse sur la tablette

1. Ouvrir `https://votre-pretix/openpos/` dans Safari ou Chrome.
2. Ajouter à l'écran d'accueil (l'app affiche les instructions exactes selon
   l'OS — c'est l'écran `InstallGate`).
3. Lancer depuis l'icône, puis scanner le QR d'appairage (ou coller le code).

**Pourquoi ce filtre.** Ouverte dans un onglet, l'app affiche les instructions
d'installation au lieu de la caisse : en mode installé on a le plein écran, pas
de barre d'adresse, et le wake lock empêche l'écran de s'éteindre en plein
service (sur iPhone et iPad, à partir d'iOS 18.4 seulement — voir §3.5 et la
liste d'avant soirée, §7.0). Échappatoire volontaire : ouvrir une fois `/openpos/?browser=1` autorise
définitivement l'usage en onglet sur cet appareil — être verrouillé hors de sa
caisse le soir d'un événement est une panne pire qu'un bénévole dans un onglet.

**Nommer l'app.** L'étiquette sous l'icône vaut « Open POS » par défaut :

```bash
python -m pretix shell -c "from pretix.base.settings import GlobalSettingsObject; GlobalSettingsObject().settings.set('openpos_app_name', 'Votre lieu')"
```

C'est un réglage global (le manifeste est servi depuis une URL unique). Les
appareils déjà installés gardent l'ancien nom jusqu'à réinstallation de l'icône.

### 3.5 Android et iOS : ce qui diffère réellement

La caisse tourne sur les deux, mais pas par accident — les deux plateformes ne
proposent ni les mêmes API ni les mêmes gestes, et chaque écart est traité :

| Sujet | Android (Chrome) | iOS (Safari) |
|---|---|---|
| Installation | `beforeinstallprompt` intercepté : l'écran d'accueil propose un vrai bouton **Installer** | Aucun équivalent : les trois étapes Partager → Sur l'écran d'accueil restent la seule voie, et sont affichées telles quelles |
| Détection du mode installé | `display-mode: standalone` | `navigator.standalone`, qu'Apple n'a jamais remplacé — les deux sont consultés |
| Geste **retour** | Ferme le panneau ouvert, pas la caisse (chaque panneau empile une entrée d'historique) | N'existe pas |
| Lecture des QR | jsQR, jamais `BarcodeDetector` | Idem — l'API est derrière un drapeau sur 17 et cassée depuis 18 |
| Écran allumé | Wake Lock | Wake Lock dans Safari depuis 16.4, mais **dans une app ouverte depuis l'écran d'accueil seulement depuis iOS/iPadOS 18.4** (bogue WebKit 254545) : avant, l'écran s'éteint au délai du verrouillage automatique quoi que l'app demande, et elle n'a aucun moyen de le savoir — d'où la ligne de la liste d'avant soirée (§7.0). Le mode économie d'énergie le refuse — c'est un verrou de veille, pas un blocage du bouton latéral |
| Vibration au refus | Oui | Non — l'API n'existe pas sur iOS ; le verdict rouge reste la réponse |
| Lampe au scan | Bouton 🔦 quand la caméra en a une | Aucune API : pas de bouton |
| Encoche / barre de gestes | `env(safe-area-inset-*)` sur toutes les couches plein écran | Idem, `viewport-fit=cover` dans le shell |
| Clavier logiciel | Redimensionne la vue | La recouvre : les panneaux à saisie se calent en haut d'écran pour rester visibles dans les deux cas |

Le geste retour mérite un mot : dans une PWA installée, l'historique ne contient
qu'une entrée, donc un retour ferme **l'application** — panier en cours compris.
Chaque panneau ouvert empile donc une entrée et la retire en se fermant, si bien
que le retour veut dire « ferme ça » tant que quelque chose est ouvert. Le
panneau de paiement est délibérément exclu : sortir d'un encaissement à moitié
saisi par réflexe n'est pas quelque chose qu'on met à un geste de distance.

---

## 4. Le déroulé d'une vente

### 4.1 Côté app

1. **Appairage** — `POST /api/v1/device/initialize` échange le code à usage
   unique contre un token durable. L'app appelle ensuite
   `GET /organizers/<org>/openpos/` pour ne proposer que les événements où Open
   POS est réellement activé (un device peut avoir accès à un événement sans que
   l'organisateur y ait ouvert de caisse). Un seul résultat → sélection
   automatique. Le tout est rangé dans `localStorage` sous `openpos.pairing.v1`.
   Que la boutique de l'événement soit en ligne n'entre pas en compte : c'est
   l'affaire du public, aucun endpoint de la caisse ne l'a jamais demandé, et un
   événement en préparation ou qui ne vend qu'à l'entrée est justement de ceux où
   l'on porte une caisse. Le filtre a existé jusqu'en 0.15.2, et un appareil
   ayant accès à deux événements n'en montrait alors qu'un, sans sélecteur.
2. **Chargement** — `config/` et `catalog/` en parallèle. Un 401/403 (device
   révoqué ou supprimé, plugin désactivé sur l'événement) affiche le motif du
   serveur avec deux issues, *Réessayer* et *Dépairer* — sans jamais effacer
   l'appairage de lui-même. Une version antérieure le faisait ; or un CDN ou un
   pare-feu devant pretix répond avec ces mêmes codes quand il conteste une
   requête, et une caisse qui se serait dépairée là-dessus en pleine soirée ne
   se récupère qu'avec un nouveau code frappé au back-office. Quand l'appareil
   a d'autres événements, l'écran d'erreur les propose aussi, sous *ou changer
   d'événement* : sans cela une caisse restée sur un événement qui ne s'ouvre
   plus (Open POS désactivé, série sans date ce soir) n'avait que *Réessayer*
   ou *Dépairer*, alors que l'événement du soir était à un geste. Le catalogue en
   cache n'est pas utilisé non plus dans ce cas : un device révoqué qui
   vendrait sur un vieux catalogue serait refusé à la première vente, devant
   le client. Si des ventes faites hors ligne attendent encore sur l'appareil,
   l'écran les compte, avant qu'on ne presse *Dépairer* : elles y restent —
   dépairer n'efface pas la file — et partiront, sans doublon, une fois
   l'appareil appairé de nouveau sur le même événement.
   Tant que la réponse n'est pas là, l'écran le dit (« Chargement… », avec
   une roue). Sur l'écran d'erreur, *Réessayer* tourne (« Nouvel essai… ») et
   l'erreur reste affichée jusqu'à la réponse suivante, au lieu de céder la
   place à un écran vide ; une réponse arrivée après un changement
   d'événement est ignorée, puisqu'elle décrit celui qu'on vient de quitter.
   Au même moment, si l'app n'est plus celle que pretix a enregistrée pour ce
   device (une nouvelle version, ou une mise à jour du système), elle le lui
   dit par `POST /api/v1/device/update`, l'endpoint natif que pretixSCAN
   appelle après ses propres mises à jour. C'est ce qu'affiche la colonne
   logiciel de la liste des appareils de l'organisateur, qui restait sinon
   figée sur la version de l'appairage. Rien n'est envoyé quand rien n'a
   changé, parce que pretix inscrit une ligne dans l'historique du device à
   chaque fois ; ce qui a été dit est rangé sous `openpos.deviceReport.v1`.
   Un envoi qui n'atteint pas le serveur est refait au retour du réseau ; une
   réponse, même un refus, attend la prochaine ouverture.
3. **Panier** — les montants sont manipulés en **centimes entiers** côté client,
   jamais en flottants. Les quantités sont plafonnées par le stock restant quand
   le quota est fini ; le nombre affiché sur une ligne est un bouton qui ouvre
   les douze quantités d'un coup, une tournée de six ne se tape donc pas en six
   appuis (§5sexies). L'affichage suit ce qu'il y a dedans : en écran étroit le
   panier occupe la hauteur qu'il lui faut, jusqu'à 60 % de l'espace, et c'est la
   grille au-dessus qui cède du terrain — le total et le bouton d'encaissement
   restent visibles en toutes circonstances.
4. **Paiement** — l'ouverture du panneau **frappe la clé d'idempotence**. Le pavé
   numérique se lit en centimes : taper 1-2-3-4 signifie 12,34 €, il n'y a pas de
   virgule à rater dans la file. Boutons rapides : *Appoint*, 5, 10, 20, 50 ;
   celui dont le montant est celui reçu passe au vert, pour qu'un appui se voie
   même quand il n'y a pas de monnaie à rendre. Le rendu de monnaie s'affiche en
   direct.
5. **Envoi** — `POST checkout/` avec la clé, les lignes, le type de paiement, le
   montant reçu, le nom du caissier et `expected_total`. Une seule requête par
   vente à la fois : un second appui sur *Valider*, ou un second « payé » du
   lecteur, pendant que la première est en route ne repart pas. Un « pas
   maintenant » du serveur (429, trop de requêtes d'un coup) laisse le panneau
   tel quel avec son message, et *Valider* renvoie la même vente sous la même
   clé un instant plus tard ; un refus motivé (épuisé, tarif changé, tiroir
   fermé) laisse aussi le panneau ouvert, et rien n'a été vendu.

**Le paiement est écrit sur l'appareil avant de partir.** Sous
`openpos.payment.v1` : la clé, le panier tel qu'il a été annoncé, l'avoir, le
mode de paiement, le montant reçu ou débité, le caissier et l'heure — effacé
dès que la réponse est là. Une caisse tuée pendant l'attente (iOS qui reprend
la mémoire d'une app passée en arrière-plan, une tablette qui redémarre,
quelqu'un qui tire pour rafraîchir) le retrouve au lancement suivant, rouvre le
panneau sur ce panier et **renvoie la même vente sous la même clé** : si la
première requête était arrivée, le serveur répond avec la commande qu'il avait
faite au lieu d'en faire une seconde. L'écran de fin le dit (« La caisse a
redémarré pendant l'enregistrement : la vente a été gardée, une seule fois »),
et ne se referme pas tout seul. Sans réseau à ce moment-là, la vente part dans
la file hors ligne, sous la même clé et à l'heure où elle avait été payée.
Passé une demi-heure, ou sur un autre événement, rien n'est remis à l'écran —
le client est parti — mais rien n'est jeté non plus : la vente va dans la file
hors ligne, où le serveur la reconnaîtra si elle était déjà arrivée.
Jusqu'en 0.24, seul le panier revenait : le valider de nouveau frappait une
clé neuve et faisait une seconde vente si la première était arrivée, et le
vider en perdait une si elle ne l'était pas.

Sur une caisse à qui un lecteur de carte est attribué, choisir *Carte* insère
deux étapes avant celle-ci : le panier part sur le lecteur, et la vente n'est
envoyée qu'une fois le paiement validé. Le §5quinquies décrit la séquence.

### 4.2 Côté serveur

[api/sales.py](../pretix_openpos/api/sales.py), méthode `checkout()` :

```
1.  Rejeu ?           La clé d'idempotence, lue seule, avant tout le reste.
                      PosSale avec cette clé ? → oui : renvoyer la vente
                      d'origine, 200, replayed=true, quoi que dise le reste de
                      la requête. Fin. Une clé absente ou malformée : 400.

2.  Résolution        Chaque ligne doit être un produit filter_available(channel=openpos).
                      Variante inconnue/inactive → 400. Produit à variantes sans
                      variante → 400. Vente rejouée hors ligne : tout produit
                      qu'une grille de caisse a pu montrer, activé ou non, en
                      vente ou non (§5ter). Panier payé au lecteur : tout
                      produit de l'événement (§6.3bis).

3.  Tarification      resolve_price() : prix de la date, sinon prix variante,
                      sinon prix produit. Le total est calculé ici, et nulle part ailleurs.

4.  Contrôle          expected_total ≠ total → 400 avec code "price_changed" et le
                      nouveau montant. Rien n'a été encaissé.

5.  Monnaie           espèces et reçu < total → 400. Sinon rendu = reçu − total.

┌── transaction atomique ────────────────────────────────────────────────┐
│ 5bis. Clé tenue     Verrou consultatif PostgreSQL sur la clé, puis on   │
│                     relit : une autre tentative a enregistré la vente   │
│                     entre-temps → réponse de rejeu, rien d'écrit.       │
│ 6.  Commande        OrderCreateSerializer, status "p" (payée), provider │
│                     openpos_cash|openpos_card, send_email=False,        │
│                     sales_channel=openpos, une position par unité.      │
│ 7.  Journal         PosSale.record() : chaîne sur la ligne précédente.  │
│                     Clé déjà prise par une autre transaction → tout est │
│                     annulé, commande comprise, et on répond le rejeu.   │
│ 8.  Renvoi          journal_seq écrit dans le payment.info_data.        │
└────────────────────────────────────────────────────────────────────────┘

9.  Après commit      order_placed, order_paid, log_action. Hors transaction :
                      un échec ici ne doit jamais annuler une commande déjà
                      payée par le client.

10. Traîne            Facture si l'événement en génère, puis perform_checkin()
                      sur chaque position d'admission pas encore entrée. Dans
                      une transaction à elle, la commande verrouillée : un rejeu
                      qui la termine en même temps attend son tour. Best-effort :
                      l'argent est dans le tiroir, un pointage raté est remonté à
                      l'app, jamais une raison d'échouer la vente.

11. Réponse           201 + code de commande, seq du journal, rendu, checked_in,
                      checkin_errors.
```

L'app affiche alors **« Faites entrer »** si des billets ont été pointés, sinon
**« Vente enregistrée »**.

### 4.3 Détails qui comptent dans cette séquence

**Une position par unité.** Trois billets = trois positions dans la commande,
chacune avec son propre QR — pas une ligne de quantité 3.

**Seuls les produits d'admission sont pointés.** Une liste de contrôle d'accès
avec `all_products=True` accepte volontiers un porte-clefs ou un t-shirt, et
pretix l'enregistrera consciencieusement. Mais « pointé » veut dire que le
porteur a franchi une porte, et une ligne de merchandising n'a pas de porte.
Sans ce filtre, la caisse annonçait aussi « faites entrer » après une vente
purement boutique.

**Le client entre quoi que dise la liste, mais le pointage n'est forcé que s'il
le faut.** Il est d'abord tenté normalement (`questions_supported=False` : une
question obligatoire ne doit pas bloquer la porte), et forcé seulement si pretix
le refuse — une règle de la liste, un produit qu'elle ne prend pas — ce que la
ligne dit alors comme le passage forcé qu'il est. pretix lit `force` comme « cet
appareil était hors ligne » : quand chaque billet vendu en caisse était forcé,
chacun apparaissait dans l'historique des check-ins et dans l'export comme un
scan hors ligne, et la seule marque capable de distinguer les vrais ne voulait
plus rien dire. Une vente encaissée hors ligne, elle, est forcée d'emblée — elle
l'a bien été — et pointée à **l'heure de la vente**, pas à celle de la reprise.

**Le compteur `seq` est réclamé de façon optimiste.** Deux caisses peuvent
committer en même temps ; c'est la contrainte unique `(event, seq)` qui arbitre,
et chaque tentative tourne dans son propre savepoint pour qu'une collision
n'empoisonne pas la transaction qui crée la commande. Ce comportement est
indulgent sur SQLite et impitoyable sur PostgreSQL — d'où
[`dev/concurrency_test.py`](../dev/concurrency_test.py).

---

## 5. Le mode contrôle d'accès

Bouton *Contrôle* de la barre supérieure, visible dès que l'événement a au moins
une liste. C'est [CheckinScreen.tsx](../frontend/src/components/CheckinScreen.tsx).

- **La liste scannée** : un événement qui en a plusieurs montre un sélecteur,
  et la liste choisie est **gardée sur l'appareil, par événement**. Elle
  survit donc à une relance — iOS qui recharge l'app en arrière-plan, une mise
  à jour — là où la porte revenait avant sur la liste par défaut sans que
  personne ne s'en aperçoive. Supprimée entre-temps dans pretix, la porte
  reprend la liste de l'événement, scanner ouvert compris : la configuration y
  est relue chaque minute.
- **Scan continu** par la caméra arrière, décodage **jsQR** en JavaScript à
  ~8 images/s sur une image réduite à 640 px de côté. Pas de `BarcodeDetector` :
  sur iOS, l'API Shape Detection est derrière un drapeau dans les Réglages sur
  17 et cassée depuis 18 — une caisse sur iPhone ne scannerait jamais rien.
  Seule la partie de l'image **visible à l'écran** est décodée : l'aperçu remplit
  la zone en coupant ce qui dépasse, et sur un téléphone tenu droit ce sont les
  deux bandes de gauche et de droite de chaque image, qu'on décodait pour rien.
  Ce qu'on voit est ce qui se lit, avec la même finesse qu'avant et moins de
  travail par image. Fermer le scanner arrête la caméra **et** la boucle de
  décodage, même fermé pendant que l'image démarrait.
- **Caméra indisponible** (une autre app la tient, autorisation refusée) : le
  cadre rouge le dit, rappelle que la **recherche par nom** en bas de l'écran
  permet de faire entrer sans caméra, et propose **Réessayer la caméra**. La
  caméra est aussi redemandée quand l'app revient à l'écran ; dès qu'elle est
  là, le message disparaît et le viseur revient — il restait affiché par-dessus
  une caméra revenue jusqu'à ce qu'on ferme et rouvre le scanner.
- **Verdict lisible à bout de bras** : vert 4 s, rouge 8 s, et un appui sur le
  verdict le referme aussitôt — le délai ne protège que l'opérateur qui n'a pas
  encore levé les yeux, il ne retient jamais une file qui avance. Un même code
  est ignoré pendant 6 s, fenêtre glissante : un billet resté devant l'objectif
  est redécodé dès que le scan reprend, et le resoumettre répondrait « déjà
  scanné » à une entrée parfaitement valable. Le garde-fou dure donc forcément
  plus longtemps que le verdict qu'il doit couvrir.
- **Vibration sur refus** : Android vibre, iOS n'expose rien de tel et ne vibre
  pas. C'est un rappel, jamais la réponse — celle-ci reste l'écran rouge.
- **Lampe** : bouton 🔦 dans la barre, affiché **uniquement si la caméra en a
  une** (`track.getCapabilities().torch`). Android l'expose depuis longtemps,
  Safari depuis iOS 17.4 — la présence du bouton dépend donc de l'appareil et de
  la version, et les capabilities sont la seule source honnête. Après chaque
  bascule, l'état réel est relu (`getSettings().torch`) : une contrainte
  `advanced` est best-effort par spécification, et un bouton qui n'allume rien
  se retire au lieu d'insister.
- **Trois verdicts, pas deux.** Vert « Entrée autorisée » quand quelqu'un entre.
  Rouge avec le motif quand c'est refusé. Et **bleu « Enregistré · pas une
  entrée »** quand le scan est accepté pour un produit qui ne fait entrer
  personne — ce qu'une liste en `all_products` autorise très bien pour un
  t-shirt. Le compteur les sépare (« 3 admis · 2 refusés · 1 sans entrée ») et
  l'effectif ne bouge pas : les mêmes règles que côté vente, où un panier de
  boissons affiche « Vente enregistrée » et non « Laissez entrer ».
  La liste des produits d'admission vient de `config/` (`admission_items`) et
  couvre **tout l'événement**, pas seulement ce qui est vendable au guichet : un
  billet vendu en ligne doit être reconnu comme une entrée. Un produit absent de
  cette liste est traité comme une admission — annoncer « pas une entrée » à
  quelqu'un qui tient un billet valable serait la pire des erreurs.
- **L'appel est celui de pretix** (`checkinrpc/redeem`), pas un endpoint maison :
  le moteur de règles, les secrets révoqués ou bloqués et les motifs de refus
  exacts viennent de pretix plutôt que d'une réimplémentation qui dériverait.
  L'explication que pretix joint à un refus par règle (une plage horaire, par
  exemple) est affichée sous le motif ; un motif que cette version ne connaît
  pas s'affiche « Refusé », jamais sous forme de clé technique.
- **`questions_supported: false`** : la caisse n'a pas d'écran de questions, donc
  pretix refuse avec un motif explicite au lieu de renvoyer un « incomplet »
  inexploitable.
- **Recherche par nom** (`checkinrpc/search`) quand un code ne passe pas : nom
  partiel, e-mail ou code de commande dans un seul champ. **Trois caractères au
  moins**, espaces non comptés : le serveur refuse en 403 une recherche plus
  courte, qui ramènerait une bonne part de la liste des invités, secret de
  chaque billet compris (§2.3) ; la caisse n'envoie donc jamais moins. La porte
  n'a jamais eu besoin que de retrouver un porteur.
- **QR uniquement.** jsQR ne lit ni Code128 ni PDF417 ; un billet imprimé avec un
  code-barres non-QR doit passer par un lecteur douchette en mode clavier.

### 5.1 Le compteur de présents

Le second bouton du bas — un quart de la barre, la recherche par nom gardant le
reste — affiche en continu le nombre de **personnes actuellement sur place**.
Le chiffre vient du serveur (`openpos/attendance/`), jamais d'un décompte tenu
dans le navigateur : plusieurs portes scannent le même événement, et les billets
vendus au guichet sont pointés à la vente. Une caisse qui compterait ses propres
scans ne connaîtrait qu'un tiers de la salle.

Il se rafraîchit **toutes les 60 s**, et **1,2 s après chaque scan accepté** —
assez tard pour qu'une rafale de billets ne fasse qu'une requête, assez tôt pour
que le compteur ait bougé quand l'opérateur relève les yeux du verdict.

Un appui ouvre le détail : le total en gros, puis un organigramme qui montre d'où
il sort.

```
                   ┌──────────────────┐
                   │ Billets attendus │   positions valables sur la liste
                   │       220        │   (payées, + en attente si la liste
                   └────────┬─────────┘    les inclut), admission seulement
              ┌─────────────┴─────────────┐
     ┌────────▼────────┐        ┌─────────▼──────────┐
     │     Entrés      │        │ Pas encore arrivés │
     │       141       │        │         79         │
     └────────┬────────┘        └────────────────────┘
        ┌─────┴─────┐
┌───────▼──────┐ ┌──▼────────┐
│  Sur place   │ │ Ressortis │   scan de sortie postérieur au dernier
│     128      │ │    13     │   scan d'entrée
└──────────────┘ └───────────┘
```

Le dernier niveau n'apparaît que si la liste enregistre des sorties — sans quoi
« entrés » et « sur place » sont le même chiffre, et l'organigramme le dit
directement. Suivent une barre de remplissage, puis le détail par produit.

**Seuls les produits « billet d'admission » sont comptés.** Une liste de contrôle
en `all_products` accepte volontiers un t-shirt et pretix enregistre le scan,
mais une file de merchandising n'a pas de porte : compter ces scans répondrait à
« combien d'objets ont été scannés » quand la question posée est « combien de
personnes sont dans la salle ». C'est aussi le seul écart possible avec les
chiffres du back-office pretix, donc les scans hors admission sont affichés à
part plutôt que passés sous silence.

Le calcul des présents est celui de pretix (`CheckinList.positions_inside_query`),
pas une reprise maison : entrée puis sortie puis nouvelle entrée, la personne est
dedans.

Dans une série, les chiffres suivent une date, comme le compteur du scanneur
(§5.2) : celle de la liste si elle est réservée à une date, sinon celle que la
caisse vend ce soir. Une liste ouverte à toutes les dates comptait, jusqu'à la
0.21.1, les billets de toute la saison — trois mille attendus, à une porte qui
en attend deux cents ce soir.

La page *Arrivées* du back-office (§2.5) lit ce même calcul : ses *entrés* sont
ceux du téléphone.

### 5.2 Le compteur du scanneur

Sous les boutons, deux lignes :

- **« Cet appareil : 64 admis · 3 refusés »**, suivi de « 1 sans entrée » pour
  un t-shirt scanné et de « 2 à envoyer » pour les scans que pretix n'a pas
  encore reçus ;
- **« Cet événement, toutes portes : 196 admis »**.

Ce compteur était tenu par l'écran, et repartait à zéro dès que l'app se
rechargeait — ce qu'iOS fait à une app laissée un moment en arrière-plan : c'est
le retour des scanneurs de la première soirée. Il vient maintenant de pretix, par
le bloc `scans` de `attendance/`, compté sur les lignes de check-in de tout
l'événement, quel que soit le jour du scan. La 0.18.0 ne comptait que la soirée,
depuis 6 h comme le relevé de caisse, et un téléphone qui avait fait entrer
soixante-dix personnes y lisait zéro les jours suivants. Ce qui est compté :

- un **scan** est un check-in arrivé par l'API de scan avec un code
  (`raw_source_type` renseigné), de cette app ou de pretixSCAN. Le pointage fait
  à la vente n'en est pas un, ni un pointage automatique ;
- entrées seulement, sur toutes les listes de l'événement. Dans une série, le
  compteur suit une date : celle de la liste si elle est réservée à une date,
  comme les autres chiffres de la liste, sinon celle que la caisse vend ce soir
  (la plus proche s'il n'y en a pas ce soir). Il compte les scans des portes de
  cette date, et ceux de ses billets passés à une porte ouverte à toutes les
  dates ;
- **admis** : accepté pour un produit d'admission ; **refusés** : tous les
  refus, y compris ceux envoyés après coup ; **sans entrée** : accepté pour un
  produit qui ne fait entrer personne ; **hors ligne** : parmi les admis, ceux
  que pretix a reçus après coup — marqués comme tels (`force_sent`), ou arrivés
  plus de deux minutes après le scan, le seuil de pretix, pour ceux qu'une
  version plus ancienne envoyait sans marque.

L'app y ajoute ce que le serveur ne peut pas encore savoir : les scans répondus
depuis la dernière lecture, et ceux qui attendent dans la file, de quelque soir
qu'ils datent. Le dernier chiffre reçu est gardé sur l'appareil, par événement,
et une reprise qui envoie des scans l'y reporte : une app rechargée sans réseau
rouvre sur le chiffre de l'événement, pas sur zéro. Pendant qu'une reprise vide
la file, le compteur ne redescend pas : les scans envoyés restent comptés
jusqu'à ce que le chiffre du serveur les compte.

Le détail de l'effectif (bouton 👥) ajoute un tableau **par appareil** : entrés,
refusés, hors ligne, le plus actif en tête, les scans du back-office sur une
ligne à part. C'est la lecture qui répond à « a-t-on perdu des scans ? » : un
téléphone dont la ligne est plus courte que ce que son bénévole se rappelle a
fait entrer des gens dont pretix n'a jamais entendu parler.

---

## 5bis. Historique et annulation

Bouton 🧾 de la barre supérieure. C'est
[HistoryPanel.tsx](../frontend/src/components/HistoryPanel.tsx), servi par
`openpos/history/` et `openpos/cancel/`.

### Ce que la caisse montre

Les écritures de **tout l'événement**, **de cette caisse seule**. Pas du jour
calendaire : une soirée passe minuit, et couper l'historique à 00:00 le viderait
en plein service, précisément quand une correction devient probable. Au-delà de
100 écritures, la caisse affiche les plus récentes et le dit (`truncated`).
Une annulation se lit d'un coup d'œil : cadre pointillé, montant négatif en
ambre, « annule la #13 » ; la vente contrepassée porte la mention « annulée ».
Une caisse ne corrige donc que ses propres erreurs ; les autres se corrigent sur
leur propre appareil, ou en back-office. Élargir ce pouvoir à toutes les caisses
serait une autre fonctionnalité, avec d'autres conséquences.

### Ce qu'une annulation fait vraiment

Rien n'est jamais modifié ni supprimé. Corriger une commande produit **trois
documents**, là où un tableur aurait changé une ligne :

1. **La vente d'origine** reste au journal, octet pour octet — son hash continue
   de vérifier, et la chaîne avec lui.
2. **L'annulation** : `cancel_order()` de pretix, donc les mêmes effets que
   depuis le back-office — statut `canceled`, secrets de billets invalidés,
   entrée de log signée par le device, et surtout **l'avoir** émis pour la
   facture s'il y en avait une. Un `OrderRefund` marqué `done` enregistre que
   l'argent est ressorti, sans quoi pretix continuerait d'afficher le paiement
   comme encaissé. Puis une **ligne neuve** au journal, de montant négatif,
   pointant sur le `seq` de la vente et portant le motif saisi.
3. **La nouvelle vente**, si l'opérateur corrige : une commande neuve, sa propre
   facture, sa propre ligne de journal.

Conséquence directe : les recettes restent **la somme de la colonne**. Une
annulation étant négative, le tiroir se réconcilie sans arithmétique — et la
recette le dit explicitement (« 2 ventes annulées, −15,00 € : déjà déduites de
tous les montants ici »), parce qu'une caisse qui semble manquer exactement le
montant d'une vente annulée ne manque rien du tout.

### L'argent ne bouge qu'une fois

Après l'annulation, la caisse ne réclame **pas** de rendre la somme : elle
propose deux issues, et l'argent ne circule que sur l'une d'elles.

- **« Corriger la commande »** remet les articles au panier et garde l'avoir en
  mémoire. À l'encaissement, le panneau affiche « À payer 15,00 € / Avoir HWMKJ
  −18,00 € / **À rendre 3,00 €** » — ou « Reste à encaisser » dans l'autre sens.
  Personne ne compte 18 € hors du tiroir pour en réencaisser 15 aussitôt.
- **« Rendre 18,00 € et terminer »** clôt le dossier quand il n'y a rien à
  corriger. Le montant est écrit sur le bouton, pas dans un avertissement à
  côté : c'est le geste qui le porte.

La commande neuve vaut son plein montant et est enregistrée comme telle —
l'avoir est une affaire de tiroir, pas de commande. Le `cash_given` envoyé au
serveur vaut donc avoir + espèces reçues, si bien que le rendu calculé par le
serveur est exactement celui que l'opérateur compte, et que le journal se lit
comme ce qui s'est passé : un avoir imputé sur une vente neuve.

**Cet écran ne se perd pas.** C'est le seul qui dise combien rendre. Un toucher
à côté du panneau ne le ferme pas — sur un iPad en paysage, les bords assombris
sont larges —, ni pendant qu'une annulation est en route, dont ce serait la
seule chance de voir la réponse. Fermé quand même (geste retour, iOS qui
recharge l'app), il revient à la prochaine ouverture de l'historique, jusqu'à
ce que l'opérateur ait choisi l'une des deux issues, et au plus une demi-heure :
au-delà, le client est parti, et l'historique reste là pour retrouver la vente.

### Une annulation dont la réponse s'est perdue

Une annulation porte une clé d'idempotence, comme une vente : si la réponse se
perd après que le serveur a annulé, la redemande doit être reconnue comme la
même annulation — et rendre son montant, son avoir et la correction — plutôt
que comme une seconde, que le serveur refuserait. La clé est frappée au premier
appui, **gardée sur l'appareil** (par caisse et par événement) et oubliée
seulement quand le serveur a répondu, oui ou non. Réseau coupé, erreur 5xx,
proxy qui abandonne la requête (408), « trop de demandes » (429) : elle reste,
et l'appui suivant renvoie la même,
panneau refermé et app rechargée entre-temps compris. Elle vivait auparavant
dans le panneau, qui l'emportait en se fermant.

Si l'historique relu montre ensuite la vente « annulée » alors que la réponse
n'est jamais arrivée, le détail le dit (« Cette caisse a envoyé l'annulation
sans jamais recevoir la réponse ») et **Afficher l'annulation** la redemande
sous la même clé : le serveur renvoie l'annulation faite, rien n'est annulé
deux fois.

Un serveur à jour répond d'ailleurs à une vente déjà annulée par l'annulation
qui existe plutôt que par un refus :

- **« Commande déjà annulée »**, avec le montant à rendre et les deux issues :
  depuis cette caisse, on n'arrive là que par une réponse perdue, donc un
  client pas encore remboursé. Pour que ce soit vrai, la réponse d'une
  annulation marque aussitôt la vente « annulée » dans la liste, sans attendre
  sa relecture : relue sur le même réseau qui venait de faire traîner
  l'annulation, elle échouait, et la liste restée telle quelle proposait
  encore *Annuler cette commande* sur une vente dont l'argent venait d'être
  rendu — un second appui revenait « déjà annulée », montant à rendre compris ;
- **« Annulée depuis le back-office pretix »** quand c'est le back-office qui
  l'a fait : son remboursement se règle dans pretix, et rien n'est sorti ni ne
  sort du tiroir de cette caisse pour elle (*Une vente annulée depuis pretix*,
  plus bas). Pas de « Rendre 12,00 € » donc, seulement **Terminer** — et
  **Corriger** remet les articles au panier sans avoir, à encaisser en entier.

### Ce que la caisse ne fait pas à votre place

- **L'argent physique, tant qu'aucun lecteur n'est en jeu.** Espèces :
  « Rendez 3,00 € sur la caisse. » Carte prise sur le téléphone de quelqu'un :
  « Remboursez 3,00 € sur le TPE » — là, le plugin ne pilote rien et prétendre
  le contraire serait pire que se taire. Une vente encaissée sur le lecteur
  d'une caisse, en revanche, se rembourse toute seule (§5quinquies).
- **Le remboursement partiel.** Une vente s'annule en entier. Reprendre les
  articles au panier, en retirer un et réencaisser fait le même travail, avec
  une piste écrite en trois documents plutôt qu'une modification silencieuse.

### Une vente annulée depuis pretix

Une vente de caisse peut aussi s'annuler hors de la caisse : bouton *Annuler* de
la commande dans le back-office, API de pretix, annulation d'un événement
entier. pretix prévient le plugin (`order_canceled`), qui écrit alors lui-même
l'annulation au journal ([backoffice.py](../pretix_openpos/backoffice.py)) :

- **une ligne neuve**, comme depuis la caisse, qui contrepasse la vente et, s'il
  y en avait, la consigne rendue dans le même panier — le client avait payé le
  net, c'est le net qui sort de la recette ;
- **au nom de qui a annulé** : le compte pretix (son nom, à défaut son e-mail),
  ou le nom du jeton d'API ; vide quand pretix ne nomme personne, un client qui
  annule lui-même par exemple. Le commentaire saisi devient le motif ;
- **sur aucune caisse** : la page Ventes la range sur sa propre ligne,
  *back-office pretix*, et le relevé d'une caisse ne la compte pas, puisque rien
  n'est sorti de son tiroir. Le total de la soirée, lui, baisse ;
- **frais d'annulation gardés** : la ligne ne contrepasse que le reste, et porte
  les frais comme une ligne à part, pour que la colonne tombe juste sur ce que
  pretix garde.

La caisse voit ensuite la vente « annulée » et ne propose plus de l'annuler.
Une caisse dont l'historique n'était pas encore relu, et qui l'annule quand
même, reçoit cette annulation-là, avec `by_back_office: true` : rien n'est
remboursé depuis la caisse, puisque l'argent se règle dans pretix, et la
réponse le dit à l'app pour qu'elle ne fasse rien rendre. Quand c'est la
caisse qui annule, rien de tout cela ne se déclenche : elle écrit sa propre
ligne, avec sa clé, une seule fois.

**L'argent.** pretix enchaîne sur sa fenêtre de remboursement. Espèces : rien ne
change, on rembourse à la main. Carte encaissée sur un lecteur : la ligne
*Terminal de paiement (Open POS)* propose « Montant total », déjà cochée ;
valider demande à SumUp de rembourser la transaction **en entier**, sans le
lecteur ni la carte, exactement comme `cancel/` le fait pour la caisse. SumUp
répond « pas encore » (son 409, ce qu'obtient un remboursement demandé juste
après le paiement) : le remboursement reste *en cours* et le serveur le
redemande tout seul (§5quinquies, *SumUp et pretix mis d'accord*). SumUp
refuse : pretix marque le remboursement échoué, la page Ventes le liste, et la
réponse de SumUp s'affiche (§5quinquies, *Annuler une vente carte*). SumUp
ne répond pas : le message demande de vérifier la transaction dans l'app SumUp
avant de recommencer, puisque la demande a pu passer. Rembourser une partie
seulement se fait depuis l'app SumUp. Si personne ne rembourse, l'annulation
reste au journal : c'est pretix qui dit ce qui est vendu, et la commande y
apparaît avec un montant à rembourser.

**Un remboursement sans annulation.** *Créer un remboursement* sur une commande
payée coche par défaut *Marquez la commande comme en attente…*, et propose *Ne
faites rien…* : la carte est remboursée, la commande reste, et pretix ne
prévient pas le plugin. Jusqu'à la 0.22.0, la recette comptait donc encore une
vente dont le client avait récupéré l'argent. Depuis la 0.22.1, un remboursement
carte que SumUp accepte depuis pretix écrit lui-même la contrepassation au
journal, sur la ligne *back-office pretix*, au nom de qui a remboursé, et
l'historique de la commande le dit. L'API de pretix sans `mark_canceled` passe
par le même chemin. Une vente déjà contrepassée ne l'est jamais deux fois : le
bouton *Annuler la commande* de la page de commande annule avant le
remboursement, qui trouve la ligne écrite ; l'option *Annuler la commande. Tous
les billets…* de la fenêtre de remboursement, comme `mark_canceled` dans l'API,
rembourse d'abord, et c'est l'annulation qui trouve la ligne écrite.

**La réactivation.** Une commande annulée puis réactivée dans pretix revient
*payée* si personne ne l'avait remboursée : une ligne `reactivation` défait
alors l'annulation, la vente compte de nouveau, et la caisse peut de nouveau
l'annuler. Si l'argent était reparti, pretix la remet *en attente* : le client a
son argent, le journal garde l'annulation, et l'historique de la commande le
dit.

**Avant la 0.20.0**, le plugin n'écoutait pas pretix. Une vente annulée dans le
back-office restait donc dans la recette. La page Ventes les liste sous
*Annulées dans pretix, encore comptées ici*, et le bouton *Les écrire au
journal* (droit de modifier les commandes) les annule au journal **à la date où
pretix les avait annulées**, au nom de qui l'avait fait. La même liste rattrape
une annulation que le plugin n'aurait pas pu écrire sur le moment ; l'historique
de la commande le signale alors.

Ce qui ne suit pas : une commande **modifiée** dans pretix (un article retiré
par *Modifier les produits*) garde sa vente entière au journal. Pour corriger un
panier, on annule et on réencaisse.

### Les factures des ventes au guichet

**Activées par défaut**, et c'est le plugin qui s'en charge, pas les règles de
l'événement. La raison tient en une phrase : sans facture, pas d'avoir — donc
une annulation ne produirait qu'une contrepassation et un remboursement, ce qui
est correct mais incomplet.

Or les réglages de pretix ne pouvaient pas répondre à cette question. La
facturation se règle par événement (`invoice_generate` : jamais, à la demande,
**à la main depuis le back-office**, à la commande, au paiement) et par canal de
vente (`invoice_generate_sales_channels`, dont le défaut ne liste que la
boutique). « À la main » est un choix parfaitement sensé pour une billetterie en
ligne et absurde pour un guichet : personne n'ouvre le back-office pour chaque
bière vendue à une porte.

Le plugin répond donc pour **son** canal et pour lui seul
([invoicing.py](../pretix_openpos/invoicing.py)) : la case « Émettre une facture
pour les ventes au guichet » (*Open POS → Réglages*) signifie « une vente au
guichet est facturée », quoi que fasse l'événement par ailleurs. La boutique en
ligne garde exactement les règles qu'on lui a données. Décocher rend la main aux
réglages de pretix.

La case est cochée à l'activation du plugin sur un événement (hook `installed`),
et un événement où personne n'a jamais touché ce réglage est traité comme cochée
— vérifié sur un événement en `invoice_generate = "admin"` avec le seul canal
`web` : la vente produit sa facture et l'annulation son avoir, sans qu'aucun
autre réglage n'ait bougé.

### Garde-fous

| Cas | Réponse |
|---|---|
| Vente d'une autre caisse | 400, « cette vente a été faite sur une autre caisse » |
| Vente déjà annulée, sous une autre clé | 200 avec l'annulation qui tient, `replayed` et `already_cancelled` à `true` ; le bouton n'est de toute façon plus proposé |
| Rejeu de la même requête | 200 avec `replayed: true`, la première annulation est renvoyée, avoir compris |
| Clé qui désigne une autre écriture : une vente, l'annulation d'une autre caisse ou du back-office | 400 sur `idempotency_key` : rien n'est rejoué, rien n'est remboursé |
| Commande purgée (mode test) | 400 : le journal survit à la commande, pas l'inverse |
| pretix refuse l'annulation | 400 avec le motif de pretix, tel quel |

Une annulation déjà faite se retrouve plutôt qu'elle ne se refuse. Le premier
essai peut être passé côté serveur et sa réponse s'être perdue en route ; la
caisse qui réessaie après avoir refermé l'historique, ou rechargé l'app, ne peut
plus savoir que c'est le même, et envoie une clé neuve. Jusqu'à la 0.24.2, elle
recevait un 400 « déjà annulée », et l'opérateur perdait l'avoir, le montant à
rendre et le panier à corriger d'une annulation bel et bien faite. Elle reçoit
maintenant cette annulation telle qu'elle a été répondue la première fois, et
le remboursement carte que le premier essai n'avait pas atteint est terminé au
passage — sauf pour une annulation faite dans le back-office, dont on lit
seulement où en est la carte, sans rien demander à SumUp.

Une clé ne rejoue que l'annulation de la caisse qui l'a envoyée. Les clés que
le back-office donne à ses propres annulations se devinent ; rejouer l'une
d'elles depuis une caisse aurait demandé à SumUp un remboursement que la
personne au back-office avait peut-être choisi de ne pas faire.

---

## 5ter. Le mode hors ligne

Une coupure réseau pendant un événement ne doit pas arrêter la caisse : on vend,
on encaisse. Ce qui change, c'est que le serveur l'apprend plus tard — et la
difficulté n'est pas de continuer à fonctionner, c'est que la reprise soit
vérifiable. La porte, elle, ne scanne pas sans pretix : un billet n'entre que
sur sa réponse (plus bas, « La porte ne scanne pas sans pretix »).

### Comment la caisse sait qu'elle est coupée

Pas par `navigator.onLine` : il décrit une interface réseau, pas un serveur, et
sur le wifi d'une salle un téléphone est très souvent « en ligne » sur une borne
qui ne mène nulle part. La vérité vient des requêtes elles-mêmes — toute réponse
du serveur remet en ligne, toute panne de transport **et tout 5xx** mettent hors
ligne — et un `HEAD` sur `/openpos/` toutes les 10 s sert de sonde tant que la
caisse se croit coupée. Les événements du navigateur ne sont qu'un signal pour
aller vérifier.

### Ce qui continue de marcher

| | Hors ligne |
|---|---|
| Vendre | Oui, au tarif embarqué ; la vente part en file d'attente |
| Rendre la monnaie | Oui, calculé localement |
| Encaisser sur le lecteur de carte | Non : le lecteur est piloté par le serveur (§5quinquies). Choisir *Carte* ne pose rien sur le lecteur, le panneau le dit et *Espèces* reste à un geste ; au retour du réseau, *Réessayer* pose le panier |
| Scanner un billet | Non : chaque billet attend la réponse de pretix, et sans elle la porte affiche « Pas de réponse » en rouge. Jusqu'à la 0.29, elle répondait elle-même depuis une liste embarquée |
| Redémarrer la caisse | Oui : catalogue et configuration du dernier chargement sont conservés par événement, et l'app elle-même vient de la copie gardée par le service worker — sans réseau, mais aussi quand le serveur répond par une erreur 5xx ou pas du tout en 4 s (§2.6). Une caisse rouverte pendant une panne du serveur affichait auparavant la page d'erreur du proxy, et ne pouvait plus vendre |
| Historique, annulation, effectif | Non — ils demandent le serveur, et l'écran le dit |

### La porte ne scanne pas sans pretix

Un scan auquel pretix ne répond pas — réseau coupé pendant le scan, pretix qui
redémarre, pas de réponse en 8 s, un proxy qui abandonne la requête (408), un
serveur qui demande de ralentir (429) — n'est pas répondu par le téléphone. Le
verdict dit « Pas de réponse » en rouge, avec le son d'un refus : pretix n'a pas
répondu, le billet n'est pas vérifié, et il se rescanne. Rien n'est gardé sur
l'appareil, rien n'est compté. Tant que l'app se croit coupée, la ligne « Pas de
connexion : aucun billet ne peut être vérifié avant son retour » le dit sous
l'image ; chaque scan part quand même, puisque c'est la réponse de pretix qui
dit si le réseau est revenu.

Le billet rescanné repart sous le `nonce` de la tentative restée sans réponse :
si la première requête était arrivée et que seule la réponse s'est perdue,
pretix reconnaît le scan qu'il a déjà et répond oui, au lieu de « Déjà scanné »
pour quelqu'un qu'il vient de faire entrer. Ce `nonce` ne vaut que pour ce billet
sur cette liste, et il est oublié dès que pretix a répondu pour le billet.

**Pourquoi.** Jusqu'à la 0.29, la porte répondait elle-même quand pretix ne
répondait pas, depuis une liste embarquée — le nom et le secret de chaque
billet de sa liste, chargée dès l'appairage et rafraîchie toutes les 5 min —, et
gardait le scan pour l'envoyer au retour du réseau. Des scans se sont perdus en
chemin, et la 0.30 a retiré ce mode : un billet n'entre que sur la réponse de
pretix. L'endpoint `offline/` n'existe plus, et l'app efface au démarrage la
liste et les entrées qu'une version d'avant gardait. Les scans qu'une version
d'avant avait mis en file sur un téléphone partent toujours, comme décrit
ci-dessous : une mise à jour ne les perd pas.

### Ce qu'une vente hors ligne porte

Une vente encaissée pendant la coupure porte **le prix que la caisse avait en
mémoire**. C'est le seul endroit de tout le plugin où un prix vient du client, et
c'est assumé : le client a payé cette somme, c'est un fait, pas une proposition.
Le bloc `offline` de `checkout/` est ce qui l'autorise, et rien d'autre — un prix
envoyé sans lui reste refusé en 400.

### La reprise

À la reconnexion, la file part **dans l'ordre, une écriture à la fois**, et
seulement si personne n'est en train d'encaisser. Trois règles gouvernent tout :

1. **On ne retire de la file que ce que le serveur a pris.** Chaque écriture
   porte la clé qui la rend idempotente — clé d'idempotence pour une vente,
   `nonce` pour un scan. Une réponse perdue au retour coûte une requête en trop,
   jamais une vente en double : vérifié, un rejeu d'une vente déjà synchronisée
   ne crée aucune ligne.
2. **Tout ce qui n'est pas un refus motivé = « pas maintenant ».** Un refus
   motivé, c'est un 400 qui porte ses raisons : le serveur a lu *cette*
   écriture et n'en veut pas. Tout le reste — panne réseau, 5xx, appareil
   refusé (401, 403), adresse introuvable (404), délai dépassé (408), trop de
   requêtes (429) — arrête la reprise là, et l'écriture garde sa place avec
   toutes celles qui la suivent, sous les mêmes clés.
   *Se tromper dans ce sens coûte une requête ; se tromper dans l'autre sort une
   vente encaissée de la file et elle n'arrive jamais — c'est le bug qu'une
   première version de ce code avait, trouvé en coupant vraiment le serveur.*
   Jusqu'en 0.24, tout 4xx comptait encore pour un refus : une tablette
   révoquée classait une à une toutes ses ventes en refusées, et n'avait plus
   rien à envoyer une fois appairée de nouveau.
3. **Aucun refus n'est avalé.** Une écriture refusée passe dans une liste qui
   survit aux redémarrages et reste affichée jusqu'à ce qu'un humain la traite.
   Elle y est écrite avant de quitter la file : un appareil dont la mémoire est
   pleine la garde dans la file, arrête la reprise et le dit (« La mémoire de
   cet appareil est pleine… »), plutôt que de la perdre entre les deux.

Un scan mis en file par une version d'avant la 0.30 part comme pretix attend
qu'un scan hors ligne parte : **forcé**, avec son heure d'origine. pretix
l'enregistre quoi qu'il répondrait maintenant — la personne est entrée sur la
réponse donnée à ce moment-là — et le **marque comme scan hors ligne** : icône
de nuage et heure de réception dans l'historique des check-ins, colonne dans
l'export « Journal d'enregistrement ». Un billet passé entre-temps à une autre
porte y figure comme un passage forcé, pas comme le refus de quelqu'un qui est
déjà dans la salle. Un **refus** donné hors ligne part
aussi, vers `failed_checkins`, l'endpoint de pretix pour ça (celui de
pretixSCAN) : il apparaît comme « Échec en mode hors connexion », rattaché au
billet quand le code en désigne un. En ligne, pretix écrit lui-même chaque refus ;
hors ligne, rien n'en gardait trace.

La reprise part dès que le réseau revient, puis est retentée toutes les 15 s
tant que quelque chose attend. Une requête qui échoue aussitôt suivie d'une qui
passe ne se voit pas comme un retour du réseau : vérifié contre un vrai pretix,
des scans restaient ainsi sur le téléphone, réseau revenu, jusqu'à la
réouverture de l'app. Un 429 dit combien attendre (`Retry-After`) : les reprises automatiques
attendent ce temps-là, un quart de minute s'il n'a rien dit ; *Envoyer
maintenant* part quand même, puisque c'est quelqu'un qui le demande.

Chaque vente rejouée porte, à côté de son heure d'origine (`recorded_at`),
l'heure de l'appareil au moment où elle part (`sent_at`). Les deux viennent de
la même horloge : mises en face de celle du serveur, elles lui donnent de quoi
corriger l'heure d'une tablette mal réglée. Mieux vaut que l'horloge soit
juste, cela dit, et la caisse le signale : elle compare la sienne à l'heure du
serveur (`server_time`, dans la réponse de `config/` et du rapport d'état
ci-dessous), en tenant compte du temps de la requête, et au-delà de deux
minutes d'écart un bandeau le dit — « L'horloge de cet appareil a 7 min
d'avance : les ventes hors ligne seraient mal datées. Réglages › Général ›
Date et heure › Réglage automatique. » Il disparaît de lui-même à la réponse
suivante du serveur, une fois l'heure remise.

**Le back-office sait ce que chaque appareil garde.** Une vente faite hors
ligne n'existe que sur une tablette tant qu'elle n'est pas partie, et la
question, avant de fermer, est de savoir laquelle aller chercher. Chaque
appareil appairé dit donc au serveur (`POST openpos/status/`, au niveau de
l'organisateur) combien de ventes il a en attente, l'heure de la plus
ancienne, l'heure du dernier envoi où tout est parti, et sa version : au
lancement, chaque minute, trois secondes après que la file a cessé de bouger —
pas à chaque vente d'une reprise —, et au retour du réseau s'il n'en est pas
parti un dans la minute, pour qu'un réseau qui va et vient ne fasse pas un
rapport à chaque retour. Rien ne se voit sur la caisse : un rapport qui ne
passe pas repart à l'occasion suivante, et ne met jamais la caisse hors ligne à
lui seul. Un rapport que le serveur refuse (400, 401, 403) n'est pas renvoyé
tel quel toutes les minutes : le suivant part quand il a du nouveau à dire, ou
après un nouvel appairage.

Une vente qui appartient à **un autre événement** — la caisse a changé
d'événement avec une file non vide — n'est ni envoyée ici ni bloquante : elle est
enjambée, comptée, et le panneau dit à quel événement elle attend de revenir. Un
scan, lui, part quel que soit l'événement de la caisse : il désigne sa liste, et
la liste son événement.
Elle arrêtait la reprise autrefois, ce qui suffisait à figer toute la file
derrière elle, avec un badge qui comptait et un bouton « Envoyer maintenant » qui
n'envoyait rien sans expliquer pourquoi.

Le panneau de synchronisation (badge de la barre supérieure) montre à tout
moment ce qui reste à envoyer, ce que le dernier envoi a fait, et trois choses
qu'il faut lire :

- **Pourquoi l'envoi s'est arrêté**, quand il s'est arrêté avant la fin. « Le
  serveur refuse cette caisse : … Les ventes en attente restent ici. Si elle a
  été révoquée, appairez-la de nouveau sur cet événement : elles partiront
  alors, sans doublon. » — « Le serveur demande d'attendre : nouvel essai à
  22:41:30. Rien n'est perdu. » — ou le motif du serveur, en clair. Sans
  réseau, ou face à un serveur en panne, le haut du panneau dit déjà « Pas de
  connexion » et rien n'est ajouté. Jusqu'en 0.24, un envoi arrêté ne disait
  rien, et le badge continuait de compter.

- **Écarts de tarif** — « BQSTY : Plein tarif encaissé 13,00, le tarif dit
  14,00 ». Un prix a bougé dans le back-office pendant que la caisse ne pouvait
  pas l'apprendre. Personne ne peut corriger ça depuis la caisse ; le taire
  serait pire.
- **Entrées contestées** — « Untel est entré hors ligne, mais le billet a été
  refusé à l'envoi : billet inconnu », pour un scan qu'une version d'avant la
  0.30 avait gardé. Forcé, un scan n'est plus refusé que pour ce qu'un passage
  forcé ne franchit pas. La personne est dans la salle de toute façon ; c'est le
  prix d'un scan hors ligne, et l'organisateur doit le savoir.

### Ce que ça enregistre côté serveur

Une vente rejouée est une vente normale, à trois détails près : la ligne de
journal porte `offline = True`, son `datetime` est **l'heure réelle de la vente**
(pas celle de la reprise), et le paiement de la commande porte cette même heure.
La commande, elle, est bien créée à la reprise — c'est la vérité, et le journal
garde l'autre moitié. Un scan rejoué depuis la file d'une version d'avant la
0.30 porte lui aussi son horodatage d'origine, et la marque hors ligne de
pretix.

**Et elle n'est pas refusée parce que le catalogue a bougé.** L'argent est dans
le tiroir et le billet dans une main : refuser à ce moment n'annule pas la vente,
ça la laisse dans un navigateur, hors de pretix *et hors du journal* — c'est-à-dire
exactement là où un journal en ajout seul existe pour qu'elle ne soit pas. Donc
un rejeu est créé avec `force`, et résolu sur tout ce qu'une grille de caisse a
pu montrer plutôt que sur le seul catalogue du jour :

| Ce qui a changé pendant la coupure | Vente en direct | Vente rejouée |
|---|---|---|
| Quota épuisé | refusée (rien n'a été encaissé) | enregistrée |
| Période de vente terminée (« disponible jusqu'au ») | refusée | enregistrée |
| Produit désactivé (après la soirée, typiquement) | refusée | enregistrée |
| Déclinaison désactivée, retirée du canal Open POS ou hors de sa période de vente | refusée | enregistrée |
| Produit retiré du canal Open POS | refusée | **refusée** (`item_not_sold`) |
| Produit ou déclinaison qui n'a jamais existé | refusée | refusée |
| Tarif modifié | prix serveur appliqué | prix encaissé conservé, écart signalé |

Un survendu reste un survendu : c'est un fait à réconcilier après la soirée, et
`offline = True` est précisément ce qui permet de retrouver ces lignes-là.

**Mais un rejeu ne peut pas prétendre à plus qu'une caisse n'a pu faire.** Un
rejeu, c'est la parole de la caisse. Elle est prise — au prix dit, au-delà d'un
quota épuisé — parce que l'argent a bougé ; elle n'est pas prise pour ce
qu'aucune caisse n'aurait pu produire, sans quoi une tablette qui se *dit* hors
ligne pourrait enregistrer n'importe quel produit à n'importe quel prix :

- **Seulement ce qu'une grille de caisse a pu montrer** : un produit du canal
  Open POS, que pretix montre sans bon de réduction (pas « masqué sans bon »),
  vendu seul (pas « seulement en lot », pas dans une catégorie de compléments ni
  de vente croisée seule). Qu'il soit encore activé ou encore dans sa période de
  vente, c'est justement ce qui a pu changer depuis la soirée : ce n'est pas
  demandé. Un produit qui n'exige un bon qu'« avec information » reste montré
  par la grille et vendu en direct ; son rejeu passe aussi. Refus :
  `item_not_sold`.
- **Rien sous zéro, sauf une consigne rendue** (`refund: true`). Zéro passe — un
  billet offert existe — et l'écart au tarif est signalé. Refus :
  `negative_price`.
- **Un motif seulement sur le produit des montants libres.** Refus :
  `free_amount_elsewhere`.
- **Tout écart au tarif est signalé**, motif ou pas, sauf sur le produit des
  montants libres, qui n'a pas de tarif.
- La fenêtre de **sept jours** ne bouge pas : une caisse peut rester fermée un
  week-end avec une file dedans.

Pour arrêter la vente d'un produit pendant une soirée où une caisse peut être
coupée, réglez sa **fin de période de vente** (ou son quota à zéro, ou
désactivez-le) plutôt que de le retirer du canal Open POS : c'est ce dernier
geste qui dit « aucune caisse ne vend ça », et un rejeu d'une vente de ce
produit serait refusé.

**Une vente carte déjà payée au lecteur mais mise en file** (le réseau est tombé
entre le « payé » du lecteur et l'encaissement) n'est jugée sur aucune de ses
lignes : elle est enregistrée depuis le panier épinglé quand le lecteur a été
sollicité (§6.3bis), quoi que la file dise des prix ou du total. Avant, un prix
modifié entre-temps faisait refuser le rejeu (« la somme des lignes ne correspond
pas au total encaissé ») : carte débitée, pas de commande. Sans paiement lecteur
réussi derrière, une vente carte rejouée par une caisse qui a un lecteur reste
refusée (`terminal_required`).

### Les limites, dites franchement

- **La file vit sur l'appareil.** Tablette perdue ou effacée avant la reprise,
  ventes perdues. `navigator.storage.persist()` est demandé pour réduire le
  risque d'éviction, mais il n'y a pas de miracle : l'appareil *est* le registre
  tant qu'il n'a pas parlé. Ce qu'il peut faire, c'est le dire : une caisse qui
  envoie son état (`status/`, §8) dit au serveur combien de ventes elle garde
  et depuis quand, et le back-office l'affiche là où l'on compte l'argent
  (§5septies).
- **Pas de scan hors ligne.** Sans réponse de pretix, la porte ne fait entrer
  personne d'elle-même : elle le dit, et le billet se rescanne. C'est le choix
  de la 0.30, après des scans perdus par le mode hors ligne d'avant ; ce qu'une
  porte fait de ses invités pendant une coupure se décide en dehors de l'app.
- **Pas d'annulation hors ligne.** Un avoir demande le serveur.
- **Un rejeu peut encore être refusé**, mais seulement pour une raison qui ne
  vient pas de la soirée : une file corrompue en stockage (les lignes ne
  totalisent pas ce qui a été encaissé), une vente datée dans le futur, ou une
  vente vieille de plus de sept jours — à ce stade c'est une restauration de
  sauvegarde, pas une coupure réseau. Le refus part alors dans la liste affichée
  jusqu'à ce qu'un humain la traite.
- **L'heure d'une vente est celle de la caisse, remise à l'heure du serveur.**
  Une tablette dont l'horloge avance de six minutes datait chaque vente de la
  coupure six minutes dans le futur, et la reprise les refusait toutes. La caisse
  dit maintenant l'heure de son horloge en envoyant (`sent_at`), le serveur en
  déduit l'écart et corrige l'heure de la vente avant de la juger, au-delà d'une
  minute d'écart ; la commande garde la trace de la correction. Une app qui
  n'envoie pas `sent_at` est jugée comme avant. `config/` donne aussi
  `server_time`, pour que la caisse puisse signaler une horloge fausse avant que
  ça compte.

---

## 5quater. Montant libre et consigne

Deux boutons qui n'existent pas tant qu'un produit ne leur est pas affecté dans
*Open POS → Réglages*. Ils apparaissent alors en tête de la grille, avant le
catalogue et hors des onglets : ni l'un ni l'autre n'appartient à une catégorie,
et tous les deux doivent rester à un doigt quel que soit l'onglet ouvert. Ils
sont dessinés en pointillés plutôt qu'en plein, pour qu'une main qui vise une
bière ne tombe pas dessus.

### Le montant libre

Pour ce qui n'a pas de produit : un verre cassé, un don, une assiette à un
stand. Le caissier tape un montant sur le même pavé que l'encaissement — 1-2-3-4
donne 12,34 — et un **motif**, obligatoire. Le bouton *Ajouter au panier* reste
éteint tant qu'il manque l'un des deux.

La ligne va au panier comme une autre, avec le motif pour étiquette : « Divers »
serait le même mot sur toutes et ne répondrait à rien. Deux montants libres font
deux lignes, même au même prix, parce que ce sont deux choses différentes.

Ce que ça produit côté serveur :

- la position de commande est booquée sur le produit désigné, au montant tapé ;
- le **motif est écrit sur la ligne du journal**, donc dans l'export CSV
  (`3× Divers — verre cassé`), qui est le registre qui survit à la commande ;
- il est aussi recopié dans le **commentaire de la commande** pretix, pour être
  lisible depuis le back-office sans ouvrir le journal.

Les garde-fous sont au §6.1. Le seul point de conception à retenir : une
correction d'annulation reprend une ligne de montant libre **telle qu'elle a été
écrite**, prix compris, au lieu de la re-tarifer depuis le catalogue comme les
autres — il n'y a aucun tarif d'où la reprendre, et le prix du produit support
est un zéro de convention.

### La consigne

La consigne **se vend comme n'importe quel produit** : créez « Consigne
gobelet » à 1 €, canal Open POS, un quota, et elle est dans la grille. Rien de
particulier là-dedans.

Le retour, lui, ne peut pas être une ligne de commande pretix : **le total d'une
commande ne peut pas passer sous zéro**, et la file de fin de soirée, ce sont des
gens qui rendent leurs gobelets sans rien acheter. Il est donc enregistré comme
une écriture de journal à part, de type `deposit_refund`, montant négatif,
**sans commande**.

Ce que ça donne pour « quatre bières et je rends trois gobelets » :

| # | Type | Commande | Montant |
|---|---|---|---|
| 41 | `sale` | CMD8K | 12,00 € |
| 42 | `deposit_refund` | — | −3,00 € |

Le client pose 9 €. Le journal garde les deux événements séparés : quatre bières
vendues à 12 €, et 3 € sortis pour des gobelets rendus. Le tiroir reste la somme
pure de la colonne `total` — 12 − 3 = 9 — comme il l'est déjà avec les
annulations. C'est l'invariant sur lequel tout le reste tient.

**La commande pretix, elle, vaut 9 €**, parce que c'est ce qui a été payé pour
elle : les quatre bières restent quatre bières de lignes de commande, à 12 €, et
la consigne rendue est une ligne de frais négative de −3 € à côté — la forme que
pretix utilise lui-même pour une carte cadeau utilisée. La recette du bar n'est
donc pas minorée : les 12 € sont toujours là, en lignes de commande.

C'est un changement par rapport aux versions ≤ 0.11.0, où la commande valait les
12 € des bières. Le compte de pretix était alors gonflé de chaque consigne rendue
— contre le tiroir, et contre SumUp sur un panier carte, puisque le lecteur ne
prélève que le net. Et l'annulation rendait ces 12 € : SumUp ne rembourse que sa
propre transaction, soit 9 €, et la caisse annonçait « déjà remboursé » — le
client repartait avec 3 € de moins que ses gobelets. Maintenant les quatre
chiffres concordent : le lecteur, la commande, l'encaissement et le
remboursement.

Si le panier passe sous zéro, la ligne de frais s'arrête à la vente : une
commande pretix ne peut pas valoir moins que rien. Le reste demeure où vit déjà
un retour sans vente, dans l'écriture de journal, hors de toute commande.

Trois conséquences à connaître :

- **Le rendu de monnaie se calcule sur le net.** Un billet de 10 € contre 9 € à
  payer, pas contre les 12 € que vaut la commande. Se tromper là-dessus rend le
  mauvais montant, devant le client, à chaque fois.
- **Un panier qui passe sous zéro n'encaisse rien.** Le pavé disparaît, le
  panneau affiche *À rendre*, et `cash_given` part à `null` : aucun billet n'a
  traversé le comptoir.
- **Une consigne se rend en espèces, et c'est une contrainte du réseau, pas un
  choix.** Un remboursement carte se fait toujours *contre une transaction
  d'origine* : l'API de SumUp n'a qu'un seul point d'entrée,
  `POST /v1.0/merchants/{code}/payments/{transaction_id}/refunds`, et le montant
  ne peut pas dépasser celui de cette transaction. Il n'existe pas de
  remboursement libre où le client présente sa carte et repart avec 3 €. Or rien
  ne rattache trois gobelets rendus en fin de soirée à la tournée qui les a
  vendus. Le tiroir est donc la seule sortie possible pour un retour de
  consigne. Ce qui se rembourse par API, et très bien, c'est **l'annulation
  d'une vente carte** : la transaction est connue, elle se rembourse totalement
  ou partiellement, sans le TPE et sans la carte du client.
- **Un retour ne s'annule pas depuis la caisse.** Il n'y a pas de commande à
  avoirer. Reprendre la consigne, c'est une consigne vendue, et c'est déjà un
  appui sur la grille.

Deux limites assumées :

- **Rendre une consigne ne remet pas de stock.** Le quota du produit de consigne
  est consommé à la vente et n'est pas rendu au retour : mettez-le en illimité.
- **Annuler une vente mixte contre-passe les deux moitiés.** Le client a posé le
  net sur le comptoir : lui rendre la vente sans reprendre la consigne laisserait
  le tiroir court du montant de la consigne pour le reste de la soirée, un écart
  que personne ne peut expliquer à 1 h 30. L'écriture de contre-passage de la
  consigne dérive sa clé de celle de l'annulation, donc une annulation rejouée ne
  la repasse pas deux fois. Ce que la caisse ne fait pas à votre place : reprendre
  les gobelets, qui sont chez le client.

---

## 5quinquies. Le lecteur de carte SumUp

Une caisse à qui un lecteur est attribué encaisse la carte **sur ce lecteur**,
et le serveur n'enregistre pas une vente carte que le lecteur n'a pas validée.
C'est la règle qui justifie tout le reste de cette section.

Le lecteur retenu est le **SumUp Solo**, piloté par la *Cloud API* de SumUp. Un
lecteur Bluetooth s'appaire avec l'application du fabricant, pas avec une page
web : il ne peut pas être piloté depuis la PWA. La Cloud API, elle, prend une
requête HTTP côté serveur et fait sonner le lecteur. Elle couvre le Solo et le
Go, pas le Solo Lite ; le Solo doit être en firmware 3.3.24.3 ou plus récent.

**Un lecteur piloté par l'API est détaché de l'application SumUp Paiements.**
Il n'y a donc pas de repli sur l'app du téléphone en pleine soirée sans le
réappairer. C'est le seul vrai inconvénient du montage, et il vaut d'être connu
avant la soirée plutôt que pendant.

### Mise en route

1. *Organisateur → Open POS → Lecteurs de carte* — il faut le droit de
   modifier les réglages de l'organisateur (§2.5) : coller le **code marchand**
   (visible dans le tableau de bord SumUp, du genre `MH4H92C7`) et une **clé
   d'API** créée sous *Paramètres → Pour les développeurs → Clés d'API*. La clé
   est stockée sur le serveur, n'est jamais renvoyée dans la page, ne part
   jamais vers une caisse, et n'apparaît pas dans le journal de l'organisateur —
   seul le nom des champs modifiés y est écrit.
2. Sur le lecteur : menu → connecter à une application. Il affiche un **code
   d'appairage**, valable quelques minutes. Le coller dans le formulaire
   *Appairer un lecteur*.
3. SumUp répond avant que le lecteur physique n'ait acquitté, ce qui prend
   quelques secondes : l'écran dit *En attente du lecteur* plutôt que *Appairé*,
   et il suffit de recharger.
4. *Open POS → Appareils de caisse* : donner ce lecteur à la caisse, dans la
   colonne *Lecteur de carte*.

### Le déroulé d'un paiement

Deux temps, et c'est ce découpage qui fait que la carte et la commande ne
peuvent pas diverger.

1. La caisse poste le panier sur `terminal/start`. **Le serveur le tarife, garde
   ce qu'il a tarifé** (`PosTerminalPayment.positions`), et met ce total sur le
   lecteur. Il refuse tout de suite un produit épuisé, un produit qui n'est pas
   en vente au guichet, et un panier qui ne doit rien.
2. La caisse interroge `terminal/status` deux secondes après la réponse
   précédente, et jamais tant qu'une question est en route ; plus aucune ne
   part une fois le paiement réglé ou le panneau fermé, et celle qui était en
   route est abandonnée. Quand SumUp dit que l'argent a bougé, la caisse poste
   la vente sur `checkout/` avec **la même clé d'idempotence**, et **une seule
   fois** — même quand deux réponses « payé » arrivent coup sur coup, une
   relève et la réponse à une annulation pressée au moment où la carte
   passait. Le serveur retrouve le paiement, vérifie qu'il appartient à cet
   appareil, et construit la commande **depuis le panier épinglé** — pas
   depuis ce que l'app renvoie.

Une modification de tarif entre les deux temps ne change donc rien : la commande
vaut ce que la carte a payé. Une app qui enverrait un panier au lecteur et un
autre au journal fait enregistrer le premier.

Jusqu'en 0.24, les relèves partaient toutes les deux secondes pile, réponse ou
non : une relève lente — le serveur qui interroge SumUp, SumUp qui traîne — en
laissait partir d'autres derrière elle, chacune une requête vers SumUp côté
serveur, et celle qui était en route à la fermeture du panneau allait au bout
pour personne. Un 429 (trop de requêtes) sur une relève fait maintenant
attendre le temps demandé, sans rien changer à ce que la caisse sait du
paiement ; il mettait fin à l'attente comme un refus, et rendait les espèces à
un caissier dont le client pouvait être en train de payer.

**Un paiement en cours survit à un rechargement.** Il est écrit sur l'appareil
(`openpos.payment.v1`, §4.1) avant que le panier ne parte sur le lecteur. Une
caisse tuée pendant que le client tient sa carte rouvre au lancement suivant le
panneau sur ce panier, dit « La caisse demande au serveur où en est le paiement
carte en cours… », et **pose la question sous la même clé** au lieu de reposer
le panier sur le lecteur : une clé neuve serait un second débit. Payé
entre-temps, la vente est enregistrée ; toujours en attente, l'attente reprend,
avec *Annuler le paiement* ; échoué ou jamais arrivé au serveur, le panneau le
dit et les espèces restent possibles. Une caisse tuée entre le « payé » et la
réponse de `checkout/` renvoie la vente sans rien redemander au lecteur. Passé
une demi-heure, rien n'est remis à l'écran : le paiement est suivi comme un
paiement laissé de côté (ci-dessous).

### Ce qui n'est jamais cru

Le webhook de SumUp **n'est pas signé**. Sa notification porte un identifiant
d'événement, un identifiant de transaction, un code marchand et un mot du genre
« successful », et rien qui authentifie tout ça. Il est donc traité comme un
coup de coude et rien de plus : il *déclenche* une interrogation de l'API
Transactions, sur une connexion authentifiée, et c'est cette réponse-là qui est
écrite. Un webhook forgé peut, au mieux, faire faire une lecture plus tôt que
prévu.

Il s'ensuit que le webhook est **facultatif** : l'interrogation périodique fait
le même travail, une ou deux secondes plus tard. Une installation que SumUp ne
peut pas joindre — un pretix derrière un VPN, un portable sur le wifi d'une
salle — encaisse exactement pareil. Le serveur ne demande d'ailleurs pas de
`return_url` du tout si `SITE_URL` n'est pas en HTTPS : SumUp refuserait
l'appel, et un encaissement refusé devant un client coûte plus cher qu'une
seconde d'attente.

L'URL de rappel porte un jeton aléatoire par organisateur. Ce n'est pas la
frontière de sécurité — le paragraphe ci-dessus l'est — mais ça évite que la
lecture puisse être déclenchée par quiconque connaît le slug.

**Un identifiant de lecteur non plus.** Il entre dans l'adresse d'un appel que
le serveur envoie avec la clé d'API, et il arrive entre autres d'un formulaire
du back-office, que celui qui le poste remplit comme il veut :
`rdr_A/../../../v1.0/merchants/…/refunds` aurait fait d'un « oublier ce
lecteur » un remboursement. Un identifiant doit donc avoir la forme de ceux de
SumUp (`rdr_` suivi de lettres, de chiffres ou de `_`), sinon rien n'est
demandé à SumUp et l'écran dit « Ce n'est pas un lecteur SumUp. ». Chaque
partie variable d'une adresse — code marchand, lecteur, paiement, transaction —
est de plus encodée comme un seul segment, et une adresse qui sortirait de cette
forme est refusée avant que la clé ne parte avec elle.

### « On n'a pas pu demander » n'est pas « ça a échoué »

C'est la distinction sur laquelle repose tout le reste, et elle est tenue des
deux côtés :

- **Côté serveur**, une erreur SumUp qui vaut la peine d'être retentée — un
  timeout, une coupure, un 5xx — n'écrit rien. Écrire « échoué » perdrait un
  paiement passé pendant qu'un câble était débranché : de l'argent encaissé,
  aucune vente, et rien à montrer.
- **Côté caisse**, perdre le serveur en pleine attente n'affiche jamais un
  refus. Le lecteur répond à SumUp, pas à la tablette : l'écran dit que le
  paiement suit son cours et qu'il ne faut pas l'encaisser une seconde fois.
  Seul le serveur dit comment le paiement a fini — et quand il se tait trop
  longtemps, la caisse n'invente pas la fin : elle renvoie à l'écran du
  lecteur (plus bas, *Quand le serveur ne répond plus du tout*).

Quitter un paiement en cours demande deux appuis : un pour retirer le panier du
lecteur, un pour revenir. Et ce que répond l'annulation, c'est ce qui s'est
réellement passé — une carte présentée dans la même seconde est un paiement, et
la caisse est prévenue plutôt que de laisser partir un client qui a payé.

Entre l'appui et la réponse, il se passe deux à trois secondes : le serveur
demande l'arrêt au lecteur puis relit SumUp, et comme SumUp arrête le lecteur
sans attendre, cette réponse dit souvent encore « en cours » ; c'est la relève
suivante qui trouve le paiement annulé. La caisse affiche donc « Annulation du
paiement sur le lecteur… » dès l'appui, avec un bouton *Annulation…* qu'on ne
peut pas presser une seconde fois, jusqu'à ce que le paiement soit clos —
annulé, ou payé si la carte est passée entre-temps. Si rien n'est venu au bout
de dix secondes, *Annuler le paiement* revient, pour redemander l'arrêt.

Un appui sur *Annuler le paiement* pendant que le panier part encore vers le
lecteur n'est pas perdu : l'arrêt part dès que le serveur a répondu au
lancement, et pas avant. Envoyé plus tôt, il pouvait arriver le premier,
s'entendre dire qu'il n'y avait rien à arrêter et rendre les espèces au
caissier — pendant que le lancement, arrivé une seconde après, posait le
panier sur le lecteur. Un 429 sur l'arrêt ne demande rien au lecteur : la
caisse le dit, et le bouton revient pour un nouvel appui.

**L'arrêt n'est envoyé qu'au lecteur qui est encore celui de ce paiement.** SumUp
arrête ce qui est sur le lecteur, quel que soit le paiement, et deux caisses
peuvent partager un lecteur. Une caisse qui a mis un paiement de côté — le
caissier a pris des espèces pendant que le lecteur ne répondait pas — le retire
du lecteur une fois le réseau revenu, quelques minutes plus tard ; entre-temps,
l'autre caisse a pu y poser le sien. Donc, quand un paiement plus récent a été
posé sur le même lecteur, ou que le paiement a dépassé les cinq minutes pendant
lesquelles un lecteur lui est réservé, rien n'est envoyé au lecteur : le serveur
demande seulement à SumUp ce qu'est devenu ce paiement. Payé, la réponse le dit
(`successful` : une carte a été débitée, en plus des espèces que la caisse a
prises) ; clos par SumUp, il est clos comme par une relève ; encore ouvert selon
SumUp, ou SumUp injoignable, la réponse est un 400 `reader_moved_on`, qui porte
aussi l'état du paiement et `sumup_unreachable`. Le paiement n'est pas radié
pour autant : seul SumUp dit si une carte a été débitée, et la prochaine
question posée à son sujet le réglera.

### Quand le serveur ne répond plus du tout

Tenir l'attente jusqu'au retour du serveur a un prix : sur un wifi de salle
tombé pour de bon, le client reste au comptoir aussi longtemps, devant une
caisse dont aucun bouton ne fait rien. Après **quinze secondes** sans aucune
réponse sur ce paiement, le panneau propose donc une sortie, et renvoie vers le
seul écran qui sait : « Pas de réponse du serveur. Regardez l'écran du lecteur :
s'il demande encore la carte, attendez ou annulez sur le lecteur ; s'il affiche
le paiement accepté, gardez ce panier et réessayez ; sinon, encaissez en
espèces. »

- *Réessayer* repose la question **sous la même clé** : le serveur répond pour
  un paiement qu'il connaît, et pose le panier sur le lecteur s'il n'avait
  jamais reçu la demande — sans que la caisse ait à savoir laquelle des deux
  choses s'est perdue en route.
- *Espèces* redevient possible ; *Carte* reste verrouillée. Un second paiement
  carte par-dessus un premier peut-être vivant serait exactement le double
  débit que ce panneau existe pour empêcher. Les espèces partent sous la clé de
  la vente, jamais sous celle du paiement carte : c'est par cette clé que
  *Paiements carte sans vente* rapproche un paiement de sa vente, et une vente
  en espèces enregistrée dessus y ferait passer pour réglé un débit carte
  arrivé après coup.
- La première réponse du serveur referme la sortie : la caisse sait de nouveau
  où en est le paiement.

La même sortie s'ouvre quand le serveur répond, mais sans avoir pu interroger
SumUp (`sumup_unreachable` à `true`, SumUp lent ou en panne) : un « en attente »
tiré de sa ligne n'est pas une nouvelle du paiement, et ne compte donc pas comme
une réponse. Au bout des mêmes quinze secondes, le panneau dit « SumUp ne répond
pas au serveur. Regardez l'écran du lecteur… », avec les mêmes issues ; la
première réponse de SumUp la referme.

Et un arrêt que le serveur n'a pas envoyé, parce que le lecteur est passé à un
autre paiement ou que celui-ci l'a tenu plus de cinq minutes (`reader_moved_on`,
plus bas), n'est pas un refus : payé, la vente s'enregistre ; clos, l'échec
s'affiche ; encore ouvert, la sortie s'ouvre pour de bon — rien sur cette caisse
ne peut plus finir ce paiement — avec « Ce paiement ne tient plus le lecteur… ».
Encaisser en espèces le laisse alors de côté, et il est suivi comme ci-dessous.

Une caisse sans réseau au moment de choisir *Carte* n'attend pas quinze
secondes : elle ne pose rien sur le lecteur, le dit tout de suite (« Pas de
réseau : le lecteur de carte ne peut pas servir… »), et *Espèces* reste à un
geste. Quand le réseau revient, le panneau le dit et *Réessayer* pose le
panier.

**Encaisser en espèces à ce moment laisse le paiement de côté, sans
l'oublier.** Il est noté sur l'appareil (`openpos.orphans.v1` : la clé,
l'événement, l'heure, le montant) et, dès que le serveur répond de nouveau, la
caisse s'en occupe seule, une question à la fois, puis toutes les vingt
secondes tant qu'il en reste :

- **encore en attente sur le lecteur**, elle demande à l'en retirer — une
  seule fois, notée avant d'être demandée pour qu'un rechargement ne la
  répète pas ; jamais pendant que la caisse a un paiement à elle sur le
  lecteur ; et seulement dans les quatre premières minutes : ensuite le
  serveur a cessé de réserver le lecteur à ce paiement (*Deux caisses sur un
  seul lecteur*), et un arrêt pourrait tomber sur le paiement suivant ;
- **le lecteur passé à un autre paiement** (`reader_moved_on`, souvent le client
  suivant de cette même caisse), il n'est pas arrêté et reste suivi : la réponse
  dit où il en est, et la question suivante le règle ;
- **échoué ou annulé**, il est oublié : personne n'a été débité ;
- **inconnu du serveur**, au bout d'une minute, il est oublié aussi : la
  demande n'était jamais arrivée, rien n'a touché le lecteur ;
- **passé**, le client a présenté sa carte après coup, et il a payé deux fois
  si les espèces ont été prises. Un bandeau rouge le dit en haut de la caisse
  — « Paiement carte de 4,50 € (21:42) passé sur le lecteur après avoir été
  laissé de côté : aucune vente de cette caisse ne lui correspond. Si le client
  a payé autrement, il a payé deux fois — à rembourser depuis le back-office,
  dans « Paiements carte sans vente ». » — et reste affiché, d'un lancement à
  l'autre, jusqu'à ce que quelqu'un presse *Compris*.

Un paiement de côté qui n'a abouti à rien de tout ça cesse d'être suivi au bout
de vingt-quatre heures ; un paiement passé reste jusqu'au *Compris*, quel que
soit son âge. Côté serveur, tous figurent de toute façon dans *Paiements carte
sans vente* tant qu'aucune vente n'est venue en face.

Jusqu'en 0.24, l'attente ne connaissait pas de fin côté caisse : sans réseau,
*Annuler le paiement* ne pouvait pas joindre le serveur, les espèces restaient
verrouillées, et la seule sortie était de fermer l'app — le paiement restait
alors sur le lecteur, et ne réapparaissait que dans *Paiements carte sans
vente*.

### Un paiement que personne ne paie

L'API Transactions n'a rien tant qu'aucune carte n'a été présentée. Seule, elle
ne distingue pas « le client cherche sa carte » de « le caissier a appuyé sur
*Arrêter* » ou « le client est reparti ». Le serveur garde donc aussi
l'identifiant de la **demande** posée sur le lecteur (`checkout_id`, dans la
réponse de SumUp au lancement) et, tant qu'il n'existe pas de transaction, il
demande à SumUp où en est cette demande
(`GET /v0.1/merchants/{m}/readers/{r}/checkout/{checkout_id}`) :

- **échouée** ou **annulée** — l'interruption a atteint le lecteur, ou la
  demande a expiré sans personne devant — clôt le paiement tout de suite. La
  caisse peut passer en espèces, et un lecteur partagé se libère pour l'autre
  caisse sans attendre les cinq minutes ;
- **réussie** attend la transaction, qui porte l'identifiant dont un
  remboursement aura besoin ;
- **en attente**, ou pas de réponse, ne change rien.

La transaction reste interrogée la première et reste celle qui fait foi : une
carte présentée au dernier moment est un paiement, quoi que dise la demande. Un
paiement lancé avant la 0.17.0 n'a pas d'identifiant de demande et se règle
comme avant, par la seule API Transactions.

### Une caisse qui attend n'occupe pas le serveur

Tant qu'un client cherche sa carte, la caisse relève `terminal/status` toutes
les deux secondes, et chaque relève posait jusqu'à deux questions à SumUp, avec
vingt secondes de patience chacune. pretix tourne sur une poignée de processus
(deux, sur l'installation pour laquelle Open POS a été écrit) : un SumUp lent et
deux caisses en attente suffisaient à faire patienter tout le reste — les autres
caisses, la porte, la billetterie en ligne, et la sonde de santé, qui finit par
retirer le serveur du service. D'où quatre règles :

- **Une relève abandonne vite** : 3 s pour joindre SumUp, 5 s pour sa réponse
  (`POLL_TIMEOUT`, au lieu de 5 et 15). Démarrer un paiement, rembourser et la
  comparaison périodique gardent les délais longs : ils ne se répètent pas
  toutes les deux secondes. Une relève restée sans réponse répond ce que dit la
  ligne enregistrée — « en cours » —, dans la forme habituelle et en 200 : la
  caisse continue d'attendre, elle ne lit jamais un échec. Mais elle le sait :
  la réponse porte alors `"sumup_unreachable": true` (délai dépassé, pas de
  connexion, ou SumUp en panne de son côté), là où elle porte `false` chaque
  fois que SumUp a répondu — de quoi proposer au caissier une porte de sortie
  plutôt qu'un lecteur qui semble attendre sans fin. Une réponse tirée de la
  ligne enregistrée (règle suivante) répète ce qu'a trouvé la dernière
  question. L'annulation (`terminal/cancel`) suit la même règle.
- **Une question à la fois par paiement, et pas plus d'une toutes les deux
  secondes.** Une relève qui arrive pendant qu'une autre interroge SumUp sur ce
  paiement, ou moins de deux secondes après la précédente, répond depuis la
  ligne enregistrée sans rien demander ; la suivante saura. La marque est posée
  dans le cache de pretix (Redis en production, partagé par tous les
  processus) et retirée dès la réponse ; un processus tué en pleine question la
  laisse au plus vingt secondes. **Sans Redis ni memcached**, le cache de pretix
  ne garde rien : chaque relève interroge SumUp comme avant, bornée par les
  délais courts.
- **Une seule question quand elle suffit** : la demande posée sur le lecteur
  n'est interrogée que tant qu'aucune transaction n'existe, et jamais après une
  première question restée sans réponse.
- **Le rappel de SumUp n'est pas freiné** : il interroge SumUp à chaque fois,
  même si une caisse vient de le faire, parce qu'une question posée l'instant
  d'avant le paiement a pu répondre « en cours ». La caisse qui démarre un
  panier sur un lecteur partagé lit, elle, la réponse que l'autre caisse vient
  d'obtenir sur le paiement qui occupe le lecteur.

### Quand le lecteur refuse la demande

SumUp refuse de poser un montant sur un lecteur **hors ligne** (éteint, ou hors
de portée du wifi) et sur un lecteur **encore occupé** : il garde chaque lecteur
une minute après chaque demande acceptée, carte présentée ou non, si bien qu'un
paiement arrêté puis relancé aussitôt est refusé. La caisse le dit en ces
termes — « Le lecteur de carte est hors ligne. Vérifiez qu'il est allumé et
connecté, puis réessayez », « Le lecteur de carte traite encore la demande
précédente. Réessayez dans une minute » — et non plus par un « SumUp a refusé
cette demande » qui ne disait rien à personne. Rien n'a été posé sur le
lecteur : le paiement est clos, *Réessayer* repart d'une clé neuve, et les
espèces restent possibles.

### Ce que le lecteur ne fait pas

- **Un panier qui rend de l'argent.** SumUp ne rembourse que contre une
  transaction d'origine (voir §5quater) : il n'y a aucun moyen d'envoyer de
  l'argent vers une carte que rien ne justifie. Le retour de consigne se rend en
  espèces, et la caisse le dit avant de demander une carte au client.
- **Un panier réglé sur un avoir.** Le lecteur encaisserait le panier entier
  alors que la caisse détient déjà l'argent du client. En espèces, les deux
  moitiés se règlent d'un seul geste. C'est refusé, avec le motif à l'écran.
- **Une vente rejouée depuis la file hors ligne.** Un paiement lecteur passe par
  le cloud de SumUp : une caisse sans réseau n'a pas pu en démarrer un.

### Annuler une vente carte

C'est le cas où le remboursement s'automatise entièrement. La transaction est
connue, donc `cancel/` la rembourse **en totalité, par API, sans le lecteur et
sans la carte du client**, et répond ce qu'il en est :

| `card_refund` | Ce que ça veut dire | Ce que la caisse affiche |
|---|---|---|
| `none` | Espèces, ou carte prise sur le téléphone de quelqu'un | Le montant à rendre, comme avant |
| `done` | SumUp a accepté le remboursement | *Déjà remboursé sur la carte du client*, rien à rendre |
| `already` | C'était déjà fait | Idem |
| `pending` | SumUp n'accepte pas **encore** le remboursement ; le serveur le redemande | *Remboursement carte en cours…*, rien à rendre |
| `failed` | **L'argent est toujours sur la carte du client** | Un bandeau rouge, et quoi faire : rembourser depuis l'app SumUp |

Une correction de commande après une annulation carte ne porte donc **pas
d'avoir** : l'argent est reparti, ou va repartir. Le panier corrigé s'encaisse
en entier.

Un remboursement refusé se relance depuis pretix : *Créer un remboursement* sur
la commande propose la carte, et SumUp est redemandé (§5bis, *Une vente annulée
depuis pretix*). Il peut aussi se faire depuis le tableau de bord SumUp : le
serveur le voit tout seul (ci-dessous). Une fois passé, la vente quitte la liste
des remboursements refusés de la page Ventes ; le remboursement échoué reste
dans l'historique de la commande, comme pretix le garde.

**Pourquoi SumUp refuse.** Le tableau de bord SumUp refuse le même
remboursement sans dire pourquoi. Depuis la 0.22.1, le plugin garde la réponse
de SumUp sur le remboursement échoué : son statut HTTP et ses propres mots,
`422 · Refund failed. · INVALID_AMOUNT · Amount exceeds the refundable amount`
par exemple, jamais la clé d'API. Elle s'affiche sous le remboursement sur la page de
commande, dans la colonne *Réponse de SumUp* de la page Ventes, et à la suite
du message dans la fenêtre de remboursement de pretix. La caisse, elle, garde
son bandeau : ce qu'il y a à faire ne dépend pas du motif.

La demande de remboursement total porte un corps JSON vide, `{}`, comme le
client officiel de SumUp (`sumup-go`) l'envoie ; jusqu'à la 0.22.0 elle n'en
portait aucun.

SumUp répond `201` à un remboursement qu'il accepte. Jusqu'à la 0.17.0, le
plugin n'attendait que `200` ou `204` et annonçait donc `failed` pour un
remboursement passé : le bandeau rouge envoyait rembourser une seconde fois
depuis l'app SumUp un client déjà remboursé.

Dans l'historique de la commande, le remboursement apparaît comme pretix
l'écrit lui-même : *créé*, puis *effectué* ou *échoué*.

Si la connexion meurt entre l'annulation et le remboursement, la caisse
réessaie avec la même clé : le serveur lui rend l'annulation telle quelle *et*
finit le remboursement, ou répond qu'il était déjà fait. Un remboursement jamais
demandé, lui, n'est repris par rien d'autre ; un remboursement que SumUp n'a pas
encore accepté l'est, par le serveur.

**Deux demandes à la fois** (0.25.0). La caisse renvoie son annulation pendant
que la première attend encore SumUp : sous la même clé quand sa requête a
expiré, sous une autre quand l'app a été rechargée entre-temps. Chaque essai
trouvait la vente pas encore annulée et la carte pas encore remboursée : pretix
annulait la commande une seconde fois (second avoir, second remboursement,
seconde ligne au journal), et SumUp était redemandé, dont la réponse — plus rien
à rembourser — s'écrivait comme un remboursement échoué par-dessus celui qui
était passé. Désormais :

- l'annulation prend la clé, puis le tiroir, puis la commande, qu'elle relit
  sous verrou ; une annulation arrivée entre-temps est rendue telle quelle,
  `replayed` sous la même clé, `already_cancelled` sous une autre ;
- **un seul appel à la fois** demande à SumUp de rembourser un paiement
  lecteur, qu'il vienne de la caisse, de la fenêtre de remboursement de pretix
  ou de la tâche périodique : une marque dans le cache de pretix (Redis en
  production) le réserve le temps de la réponse, une minute au plus si le
  processus meurt ;
- une seconde demande de la caisse attend la première trois secondes au plus
  (le temps habituel d'une réponse de SumUp : un processus web qui attend ne
  sert personne d'autre), puis fait ce qu'un nouvel essai ferait : un paiement
  remboursé entre-temps répond `already`, sans rien redemander à SumUp. Si la
  première tient encore le paiement, la réponse est un **503**
  `refund_in_progress` : la caisse garde sa clé, et l'appui suivant donne la
  réponse. Jamais `none`, qui ferait rendre le montant en espèces pendant que
  la carte le reçoit ;
- la fenêtre de remboursement de pretix refuse, avec un message, un
  remboursement que la caisse ou la tâche est en train de demander ; la tâche
  laisse un tel remboursement à son passage suivant ;
- un remboursement marqué effectué pendant que SumUp était interrogé — par la
  comparaison avec l'historique SumUp — n'est jamais réécrit en échoué, et la
  caisse répond `already`.

Comme les autres marques du plugin, celle-ci suppose le cache partagé : **sans
Redis ni memcached**, chaque demande l'obtient, comme avant la 0.25.0.

### SumUp et pretix mis d'accord

Deux trous, trouvés avec les premiers vrais remboursements, le 24 septembre
2026, et bouchés en 0.24.0 par [reconcile.py](../pretix_openpos/reconcile.py).

**SumUp refuse un remboursement demandé juste après le paiement.** Il répond
`409 · The transaction is not refundable in its current state` ; le même
remboursement, fait depuis son tableau de bord quelques minutes plus tard, est
passé. Ce 409 n'est donc plus un refus : le remboursement reste **en cours**
(l'état *transit* de pretix, de l'argent en route, qui empêche aussi de
rembourser deux fois le même paiement), la caisse affiche *Remboursement carte
en cours* sans rien faire rendre, et le serveur redemande. La page Ventes les
liste sous *Remboursements carte en attente de SumUp*, avec la réponse de SumUp
et l'heure de la dernière demande ; la page de commande aussi. Au bout de
**trois jours** de « pas encore », ce n'est plus une question d'attente : le
remboursement passe *échoué*, dans la liste des refusés, pour qu'une personne
regarde. Même chose dans la fenêtre de remboursement de pretix et pour son API.

**SumUp demande de ralentir** (0.25.0). Il répond `429` quand un compte
l'interroge trop souvent : un soir chargé, plusieurs caisses qui attendent chacune
une carte. Rien n'est fait de la demande, et ce n'est pas un refus : un
remboursement reste en cours et redemandé, comme pour le 409, à la caisse, dans
la fenêtre de remboursement et dans la tâche périodique ; une relève d'un
paiement en cours le laisse en attente avec `"sumup_unreachable": true`, que la
caisse traite comme un SumUp injoignable. Un paiement que SumUp a refusé de
lancer n'est pas sur le lecteur : la caisse le dit, et on relance. Jusqu'à la
0.24.2, un 429 était un refus : un paiement en cours marqué échoué, un
remboursement abandonné.

**Un paiement rendu depuis SumUp n'arrivait jamais dans pretix.** Remboursé ou
annulé depuis le tableau de bord ou l'app SumUp, il restait payé dans pretix et
compté dans la recette, et un remboursement que pretix avait marqué échoué
restait dans la liste des dettes envers un client qui avait son argent. Le
serveur lit donc l'historique SumUp des paiements rendus (remboursés ou
annulés) des 30 derniers jours et met pretix d'accord avec chacun de ceux
qu'un lecteur de l'organisateur a encaissés :

- **tout le paiement rendu, commande encore payée** : la commande est annulée,
  sans e-mail, comme le ferait *Annuler la commande* de pretix, le
  remboursement est enregistré comme fait hors de pretix et marqué effectué, et
  la vente sort de la recette, au journal, **au nom de « SumUp »**, avec pour
  motif *Le paiement carte a été remboursé dans SumUp* (ou *annulé*) ;
- **commande déjà annulée**, avec un remboursement échoué par exemple : le
  remboursement est enregistré et effectué, et la vente quitte la liste des
  remboursements refusés. Depuis 0.24.1, si quelqu'un l'a déjà saisi à la
  main sur la commande (un remboursement manuel), rien n'est ajouté : l'argent
  n'est pas compté deux fois, et l'historique de la commande le dit ;
- **un remboursement en attente de SumUp** : il est marqué effectué ;
- **une partie seulement** : elle est enregistrée comme remboursement fait hors
  de pretix, que la page de commande propose de traiter. La commande reste
  telle quelle : une bière rendue n'annule pas la tournée. Annulé ensuite sur
  la commande par quelqu'un, ce remboursement n'est pas réécrit au passage
  suivant ; seule une nouvelle partie rendue dans SumUp le serait ;
- **un paiement sans vente** (*Paiements carte sans vente* de la page Ventes) :
  il quitte cette liste.

L'historique de chaque commande dit ce que SumUp a indiqué et ce qui a été fait.

**Comment SumUp écrit un remboursement** (0.24.2). Un paiement remboursé reste
« réussi » chez SumUp (`SUCCESSFUL`), dans son historique comme dans la
transaction elle-même, que le remboursement vienne du tableau de bord ou de
l'API. Le remboursement a sa propre ligne dans l'historique, de type `REFUND`
et de statut `REFUNDED`, qui désigne le paiement par son `transaction_id` ; la
ligne du paiement ne porte que le total remboursé, et la transaction liste le
remboursement parmi ses évènements. Jusqu'à la 0.24.1, le serveur demandait à
l'historique les *paiements* remboursés ou annulés : un paiement remboursé n'en
fait jamais partie, et la page Ventes disait « Remboursés ou annulés dans
SumUp : 0 », sans erreur, alors qu'un paiement venait d'être remboursé depuis le
tableau de bord. Depuis la 0.24.2, il demande aussi les lignes de
remboursement, et relit le paiement que chacune désigne pour savoir ce qu'il a
rendu en tout : deux remboursements d'un même paiement, c'est deux lignes.

**Jamais deux fois le même argent.** Le seul remboursement que le serveur envoie
est un remboursement que quelqu'un a déjà demandé, et il relit la transaction
chez SumUp juste avant : un paiement déjà rendu depuis le tableau de bord est
enregistré, pas remboursé une seconde fois. Ce sont les évènements de
remboursement de la transaction qui le disent, puisque son statut reste
« réussi » : jusqu'à la 0.24.1, cette relecture n'y voyait rien. Un paiement
rendu **en partie** pendant qu'un remboursement total attend fait échouer ce
dernier, pour qu'une personne décide.

**Quand.** À chaque passage de la tâche périodique de pretix (`runperiodic`,
que toute installation de pretix planifie déjà pour ses propres relances et
expirations), et au plus toutes les cinq minutes. Son rythme est celui que le
serveur donne à ce cron : pretix conseille entre chaque minute et chaque heure,
et son exemple le lance à :15 et :45. Rien n'est demandé à SumUp pour un
organisateur qui n'a ni paiement carte non rendu depuis 30 jours ni
remboursement en attente.

**Ce que la page Ventes en dit** (depuis 0.24.1). En haut, l'heure de la
**dernière comparaison automatique** et ce qu'elle a donné : combien de
remboursements et de paiements annulés l'historique SumUp donne (ceux que pretix
a demandés lui-même compris), combien de paiements ont été repris dans pretix,
combien de remboursements en attente SumUp a acceptés, combien attendent encore
et combien ont été abandonnés ; ou la réponse de SumUp quand son historique n'a
pas pu être lu. La ligne passe en avertissement quand aucune comparaison n'a
encore eu lieu, ou que la dernière a plus de deux heures, alors qu'il reste
quelque chose à comparer : la tâche ne tourne pas, ou plus, sur ce serveur.
Quand il n'y a rien à comparer, elle le dit. Le bouton **Comparer maintenant**
fait la même chose tout de suite, pour l'événement affiché seulement, et
demande le droit de modifier ses commandes : c'est pour qui vient de rembourser
une carte depuis SumUp et veut voir la commande le dire sans attendre. Il
n'avance pas l'heure de la dernière comparaison automatique, qui reste le
témoin de la tâche.

**Quand ça échoue.** `runperiodic` de pretix attrape ce qu'une tâche lève,
l'affiche et sort avec le code 0 : une comparaison qui échoue toutes les cinq
minutes pendant une semaine ne se voit que dans les journaux du serveur, alors
que des remboursements dus à des clients l'attendent. Chaque échec de ce
travail est donc **une ligne ERROR** du logger `pretix_openpos.reconcile`, qui
commence toujours par les mêmes mots, pour qu'une alerte la trouve :

```
Open POS periodic task failed: <étape>: <sur quoi>: <pourquoi>
```

| Étape | Ce qui a échoué |
|---|---|
| `reconcile` | La tâche entière (relevée ensuite, pour que pretix la compte aussi comme une erreur) |
| `compare_organizer` | Un organisateur entier ; les autres continuent |
| `read_history` | SumUp n'a pas donné son historique : clé révoquée, panne… (sa réponse suit) |
| `absorb_transaction` | Un paiement rendu dans SumUp n'a pas pu être repris dans pretix |
| `cancel_order` | Une commande rendue en entier n'a pas pu être annulée : ses billets font encore entrer |
| `ask_again_refund` | Un remboursement en attente n'a pas pu être redemandé |
| `refund_given_up` | Trois jours de « pas encore » : un remboursement abandonné, pour une personne |
| `compare_now` | Le bouton *Comparer maintenant* |

Un plantage est suivi de sa trace ; un refus de SumUp, de sa réponse seule. La
ligne tient sur une ligne, même quand la réponse de SumUp ou une erreur de base
de données en font plusieurs, et ne porte jamais la clé d'API. Dans les
journaux de pretix, elle est précédée du niveau, de l'heure et du nom du
logger, par exemple
`ERROR 2026-09-25 21:14:05,120 pretix_openpos.reconcile reconcile Open POS periodic task failed: read_history: …`.
Ces mots ne se traduisent pas et ne changent pas sans que l'alerte change avec
eux.

### Deux caisses sur un seul lecteur

Un bar avec deux tablettes et une seule machine entre elles, c'est un comptoir
réel, et c'est autorisé : donner le même lecteur à deux caisses ne déclenche
plus de refus dans le back-office. Les deux lignes affichent alors *Partagé avec
une autre caisse*, pour que ce soit un choix visible.

Elles se relaient, et c'est le **serveur** qui arbitre, pas l'application. Tant
qu'une caisse a un panier sur le lecteur, l'autre est refusée sur la carte avec
son panier intact — rien d'écrit, aucune clé d'idempotence consommée — et elle
voit « Le lecteur encaisse sur l'autre caisse. Attendez la fin, ou prenez cette
vente en espèces. » Presser *Carte* une minute plus tard est un premier essai
propre, pas une reprise.

Quand le paiement qui tient le lecteur est celui que cette même caisse vient de
laisser de côté (*Quand le serveur ne répond plus du tout*), il n'y a pas
d'autre caisse à aller chercher, et l'écran le dit : « Le lecteur tient encore
le paiement laissé de côté à 21:42 (4,50 €). Annulez-le sur le lecteur, ou
réessayez dans un instant. » C'est aussi vrai sur un lecteur qui n'est pas
partagé, où « l'autre caisse » n'existe pas.

SumUp refuse déjà le second encaissement de son côté, mais trop tard : au moment
de l'appel, le serveur a écrit une ligne de paiement et brûlé la clé de la caisse
sur un panier qu'aucun porteur de carte n'a jamais vu. D'où l'arbitrage avant.

Deux détails qui comptent :

- Le serveur ne se fie pas à sa propre ligne « en attente ». Elle dit *en
  attente* parce que personne n'a regardé depuis, ce qui n'est pas la même chose
  qu'un client encore devant la machine : il demande d'abord à SumUp ce qu'est
  devenu ce paiement. C'est exactement l'appel que fait l'autre caisse en
  interrogeant.
- Un paiement que SumUp dit arrêté ou expiré libère le lecteur aussitôt (voir
  *Un paiement que personne ne paie*). Un paiement auquel personne n'a jamais
  répondu, et que SumUp dit encore en attente, cesse de tenir le lecteur au
  bout de **cinq minutes**, et l'écran de la machine est effacé avant d'y
  remettre un panier. Une tablette tombée en rade avec une invite affichée aurait
  sinon coupé la carte pour le reste de la soirée, sans que personne puisse dire
  pourquoi. La ligne orpheline, elle, reste ouverte et remonte dans *Ventes →
  Paiements carte sans vente* plutôt que d'être classée au jugé.

### Ce que le lecteur dit de lui-même

L'écran *Lecteurs de carte* interroge chaque lecteur appairé : joignable ou non,
au repos, en train de prendre une carte ou **en train de se mettre à jour** (il
ne prend aucun paiement avant d'avoir fini, et un lecteur SumUp se met à jour de
lui-même à l'allumage), batterie, type de connexion, version de firmware.
C'est la question qu'on se pose vraiment avant d'ouvrir une porte — l'appairage
ne répond ni à « est-ce qu'il est allumé » ni à « est-ce qu'il est chargé ».
Jusqu'à la 0.17.0, cette colonne affichait *Inconnu* pour tous les lecteurs :
SumUp range l'état sous `data`, et le plugin le cherchait à la racine.

Un lecteur qui ne peut pas répondre s'affiche **Inconnu**, jamais *Hors ligne* :
la route d'état demande un firmware 3.3.39.0 sur un Solo là où encaisser demande
3.3.24.3, donc un lecteur entre les deux fonctionne parfaitement et n'a rien à
dire. Envoyer quelqu'un chercher une machine qui est là, en train de marcher,
serait la pire des deux erreurs. L'appel est borné à cinq secondes pour la même
raison : ne pas savoir, vite, est la réponse la plus utile pendant qu'une page
se charge.

**Les Réglages de la caisse le disent aussi**, depuis la 0.31.0, pour le seul
lecteur qu'elle pilote : un bloc *Lecteur de carte*, sous l'événement, avec une
pastille **Prêt**, **Paiement en cours**, **Mise à jour en cours** ou **Hors
ligne**, et dessous la batterie, le réseau et le firmware. Le réseau est dit
comme on le dit : **4G** pour `lte` (un Solo sur sa propre carte SIM plutôt que
sur le Wi-Fi de la salle), 3G, 2G, Wi-Fi. Hors ligne, la caisse dit de vérifier
qu'il est allumé et connecté, et à quelle heure SumUp l'a entendu pour la
dernière fois ; une batterie sous 20 % s'affiche en orange avec *à brancher* ;
un lecteur occupé sans client renvoie à *Effacer son écran*. La règle de
l'écran du back-office tient ici aussi : un lecteur dont SumUp ne dit rien est
**État inconnu**, jamais *Hors ligne*, et si SumUp n'est pas configuré pour
l'organisateur, la caisse le dit, puisqu'aucun paiement carte ne passera.

Le serveur demande à SumUp à l'ouverture des Réglages et à chaque appui sur
*Actualiser*, jamais sur une minuterie, et lui laisse le temps d'une relève de
paiement (`POLL_TIMEOUT`, trois secondes pour se connecter et cinq pour
répondre) plutôt que les cinq et cinq de la page du back-office : la réponse
occupe un des rares workers de pretix pendant qu'elle attend. L'app ne compte
pas l'échec de cette question comme une coupure : rien n'y attend, et c'est la
sonde ou la vente suivante qui disent si le réseau est tombé.

Un lecteur bloqué en attente de carte reçoit un bouton **Effacer son écran**,
qui termine l'encaissement resté dessus. Tant qu'il n'est pas effacé, le lecteur
refuse le paiement suivant comme occupé, ce qui se lit à la porte comme « le
terminal est cassé ». Ce bouton ne touche pas à la ligne de paiement :
l'interruption est au mieux tentée, SumUp ne confirme rien, et il est donc
incapable de dire si la carte avait déjà été débitée. Seule la transaction SumUp
le dit, et c'est ce que demande le règlement du paiement.

### Quand le lecteur disparaît

Un lecteur désappairé depuis le tableau de bord SumUp laisse une caisse qui
pointe sur un lecteur inconnu, et cette caisse refuse alors tout paiement carte
sans que le caissier puisse comprendre pourquoi. Les deux écrans le disent :
celui des lecteurs liste les caisses concernées, celui des appareils affiche
*inconnu de SumUp* sur la ligne. Retirer un lecteur depuis Open POS, à
l'inverse, le retire aussi de la caisse à qui il était donné — cette caisse
repart en carte déclarée, elle ne s'arrête pas de vendre.

Et si SumUp est injoignable, aucun des deux écrans ne se ferme : l'erreur
s'affiche au-dessus du tableau, les rôles restent modifiables, et un lecteur
déjà attribué reste attribué.

---

## 5sexies. Ce qui se lit et ce qui s'entend

Cette section décrit des choix d'écran. Ils n'ont pas de réglage au
back-office et ne changent rien à ce qui est enregistré ; ils existent parce
qu'une caisse se tient à bout de bras, dans une salle sombre et bruyante, par
quelqu'un à qui on parle pendant qu'il tape.

### La grille

Le premier onglet, **Tout**, remet le catalogue entier. Les autres sont les
catégories de l'événement, dans l'ordre de pretix.

**Un produit épuisé passe à la fin de sa catégorie**, pas dehors. Grisé,
toujours là : la caisse doit pouvoir dire que la buvette en vend et qu'il n'y
en a plus, sans que le pouce le rencontre en premier.

**Les photos de produits** que pretix connaît déjà (*Produits → un produit →
Image*) s'affichent en bord droit de la case, en fondu vers le fond. La case
garde exactement la hauteur qu'elle aurait sans : une grille qui grandit d'un
tiers pour porter des photos est une grille qu'il faut faire défiler un soir de
rush. Sans image, rien ne change. Ces fichiers sont gardés par le service
worker dans un cache à part, pour qu'ils ne disparaissent pas au premier trou
de réseau et qu'un déploiement ne les fasse pas retélécharger.

### Le panier

Le nombre affiché sur une ligne est un bouton. Il ouvre **Combien ?**, douze
quantités : un appui suffit, sans validation. *Retirer* vide la ligne. Le
`−` / `+` reste là pour tout le reste, et la quantité proposée s'arrête à ce
que le quota permet.

### Le son

Trois sons, synthétisés par l'app — rien n'est téléchargé, une caisse hors
réseau les fait quand même :

| Quand | Ce qu'on entend |
|---|---|
| un produit entre dans le panier | un clic court |
| un billet passe à la porte | une note brève |
| un billet est refusé | deux notes descendantes |

Cela se coupe dans *Réglages → Son*, et c'est activé par défaut.

**Pourquoi c'est là :** un navigateur sur iPhone ou iPad **ne peut pas faire
vibrer l'appareil**. Aucune version d'iOS ne l'a jamais permis. À une porte
tenue au téléphone, un refus n'était donc annoncé que par un écran rouge, au
moment précis où le bénévole regarde la personne et pas l'écran. Sur Android la
vibration existe et continue de marcher ; le son vient en plus.

**Et le bouton silence :** sur iOS, le son d'une page web obéit à l'interrupteur
physique de sonnerie, alors qu'une vidéo ne lui obéit pas. Depuis iOS 17, une
page peut réclamer la session audio dite *playback* et sortir de cette règle,
ce que l'app fait au premier appui. Autrement dit : **la caisse sonne même si le
téléphone est en silencieux**, ce qui est le comportement voulu à une porte, et
ce qui rend l'interrupteur des réglages nécessaire.

Sur un iPhone antérieur à iOS 17, le son se tait quand le téléphone est en
silencieux ; il n'y a pas de contournement propre, et le seul remède est de
sortir le téléphone du silencieux.

**Quand le son se réveille :** aucun navigateur ne laisse une page démarrer le
son sans un geste de l'utilisateur, et un refus à la porte arrive sur une image
de la caméra, pas sur un appui. L'app redemande donc le son **à chaque appui**,
où qu'il tombe, tant qu'il ne tourne pas — et pas seulement au premier : sur un
écran tactile, c'est le doigt qui se relève qui compte comme geste, pas celui
qui se pose, et l'ancienne version, qui n'essayait qu'une fois au premier
contact, pouvait rester muette toute la soirée. Un iPhone reprend aussi le son
après un appel, Siri ou un passage en arrière-plan (état « interrompu ») : l'app
le redemande dès qu'elle revient à l'écran, puis au premier appui ; si l'iPhone
ne le rend toujours pas, l'appui suivant repart sur un son neuf. Un son qui
n'a pas pu sortir tout de suite est joué s'il revient dans la demi-seconde, et
abandonné sinon — plutôt que de ressortir, au prochain appui, tous les refus
d'une demi-heure d'un coup. En pratique : **si la porte est muette, un appui
n'importe où sur l'écran la rallume.**

### Ce qui attend le serveur

Un appui que le serveur doit confirmer se voit tout de suite, et se voit tant
que la réponse n'est pas là. Un bouton qui attend dit ce qu'il fait —
*Annulation…*, *Rechargement…*, *Nouvel essai…*, *Enregistrement…* — avec une
petite roue qui tourne devant, et ne se laisse pas presser une seconde fois.
Une liste qui se charge dit « Chargement… » avec la même roue ; une liste qui
n'a pas pu l'être dit pourquoi et propose *Réessayer*, au lieu d'un
« Chargement… » qui ne finissait jamais.

**Pourquoi c'est là :** jusqu'à la 0.22.1, *Annuler le paiement* sur un
paiement carte ne changeait rien à l'écran pendant les deux à trois secondes où
le serveur arrête le lecteur et relit SumUp (§5quinquies). Une caisse qui ne
bouge pas après un appui passe pour figée, et une caisse figée se fait presser
de nouveau. Les attentes du même genre ont été reprises en même temps :
*Recharger le catalogue* fermait les réglages avant d'avoir la réponse et ne
disait rien d'un échec ; *Réessayer* quittait l'écran d'erreur pour trois points
de suspension ; la barre de mise à jour ne changeait pas pendant que la
nouvelle version se charge ; à la porte, un billet envoyé à pretix sur un
réseau lent ne se signalait que par une ligne de petit texte sous l'image.

À la porte, « Vérification… » s'affiche donc sur l'image, là où l'on regarde,
mais un quart de seconde après l'envoi seulement : sur un bon réseau pretix
répond avant, et une case qui clignoterait avant chaque verdict serait du
bruit.

Les roues cessent de tourner quand l'appareil demande moins d'animations
(*Réduire les animations* sur iOS) ; les mots restent. Dans le harness,
`?slow=1` fait répondre le serveur en deux secondes et demie, le temps de
regarder chacun de ces écrans.

### Le contraste

Les deux palettes visent le niveau AA de WCAG pour tout texte à l'écran, et ce
n'est pas décoratif : la personne qui lit est en train de rendre la monnaie. Un
script du harness (`node harness/audit.mjs`) parcourt dix-sept écrans dans les
deux palettes, dont ceux qu'on ne voit que pendant que le serveur répond,
compose les fonds translucides et échoue s'il trouve un texte au-dessous du
seuil ou une cible tactile sous 44 px. Il tourne contre le serveur de
développement, pas en CI — §9.

Deux conséquences visibles : le bleu des boutons pleins est plus sombre que
celui qui sert d'encre, et **une vente annulée est barrée dans le journal**.
Elle affichait son montant comme n'importe quelle vente, avec un discret
« annulée » en gris ; la colonne se lisait alors comme une recette qui n'a
jamais eu lieu, devant la personne qui compte la caisse à deux heures du matin.

---

## 5septies. La caisse espèces

[drawers.py](../pretix_openpos/drawers.py) pour les règles,
[drawer_views.py](../pretix_openpos/drawer_views.py) pour le back-office,
[DrawerPanel.tsx](../frontend/src/components/DrawerPanel.tsx) pour la caisse.

Une **caisse espèces** est un tiroir réel : l'argent liquide d'un comptoir, et
le journal de ce qui lui est arrivé. On en crée autant qu'il y a de tiroirs, au
niveau de l'organisateur, et chaque appareil qui encaisse des espèces est
rattaché à l'un d'eux. Deux tablettes au même bar partagent le même tiroir ; la
porte a le sien, ou n'en a pas.

Pour un tiroir, une soirée est une **ouverture** : le fond de caisse compté en
début de soirée, les ventes en espèces qui s'y ajoutent, l'argent apporté ou
retiré en cours de route, un comptage à la fin, et la fermeture sur ce
comptage. L'écart entre ce qui a été compté et ce que le tiroir aurait dû
contenir est le chiffre sur lequel la soirée se juge. Un tiroir n'a qu'une
ouverture à la fois, et la base de données le garantit même si deux tablettes
appuient sur *Ouvrir* à la même seconde.

### Mise en route

1. *Open POS → Caisses espèces* : créer un tiroir par tiroir réel — « Bar »,
   « Porte » — avec son **fond de caisse habituel**. Ce montant n'est qu'une
   proposition faite sur la caisse au moment d'ouvrir : ce qui est compté ce
   soir-là fait foi.
2. *Open POS → Appareils de caisse* : dans la colonne **Caisse espèces**, donner
   à chaque appareil son tiroir. Plusieurs appareils peuvent partager un tiroir.
   Un appareil sans tiroir encaisse les espèces exactement comme avant : rien
   ne change tant que personne n'a rien choisi.

Un tiroir déjà ouvert une fois ne se supprime plus : son journal et les ventes
rattachées à ses ouvertures font partie des comptes. On l'**archive** à la
place, depuis sa propre page (bouton 🗄 de la liste) : il sort de la liste et
n'est plus proposé aux appareils, ses soirées restent consultables, et
*Réactiver* le ramène. Un tiroir ouvert ne s'archive pas ; les appareils qui lui
étaient rattachés le perdent, et encaissent les espèces sans tiroir jusqu'à ce
qu'on leur en donne un autre — la page le dit avant de confirmer. Le nom d'un
tiroir archivé reste pris : le réactiver, ou le renommer d'abord. Créer,
renommer, supprimer, archiver, réactiver, rattacher un appareil et fermer depuis
le back-office s'écrivent dans l'historique de l'organisateur.

### Sur la caisse

Un appareil rattaché à un tiroir a un bouton billet (💶) dans la barre du haut.
Tant que le tiroir n'est pas ouvert, ce bouton est signalé, un bandeau « La
caisse Bar est fermée : ouvrez-la avant d'encaisser des espèces » reste affiché,
et le panneau de la caisse s'ouvre tout seul au lancement de l'app — une fois,
et jamais par-dessus un client en cours.

- **Ouvrir la caisse** : compter le fond, billet par billet ou en tapant le
  total. *Billets et pièces* liste les coupures de la devise, avec un − et un +
  par ligne et un champ où taper directement un tas de pièces ; *Montant total*
  est un clavier qui propose le fond habituel en un geste. Le serveur vérifie un
  comptage par coupures : elles doivent exister dans la devise (euro, franc
  suisse, livre, dollars américain et canadien), et leur somme égaler le
  montant. Une autre devise se compte en tapant le total.
- **Entrée d'argent** et **Sortie d'argent** : un montant et un motif,
  obligatoire — « apport de monnaie », « enveloppe au trésorier ». Un retrait
  sans motif est la première ligne qu'on interroge dans un contrôle, et la
  dernière dont quelqu'un se souvient.
- **Doit contenir** : tant que le tiroir est ouvert, le panneau montre ce qu'il
  doit contenir, recalculé par le serveur à chaque ouverture du panneau — le
  fond, les ventes en espèces, ce qui a été rendu (annulations, consignes), les
  entrées et les sorties d'argent, puis leur somme. Les lignes encore à zéro
  sont omises, sauf les ventes.
- **Compter la caisse** : compter ce qu'il y a dans le tiroir. Une fois le
  compte enregistré, l'app le met en face de l'attendu, avec l'écart et son
  verdict (« La caisse est juste », « Il manque 5,00 € »). Recompter est
  toujours possible, et chaque comptage est gardé : le premier chiffre auquel
  quelqu'un est arrivé fait partie de la soirée autant que celui sur lequel elle
  a fermé.
- **Fermer la caisse** : sur le dernier comptage, s'il est encore à jour. Une
  vente passée sur l'autre tablette pendant le comptage le rend périmé, et
  l'app demande de recompter plutôt que de fermer sur un chiffre qui n'a pas vu
  cette vente. Une note peut accompagner la fermeture.

Le résumé de la fermeture reste affiché dans le panneau jusqu'à l'ouverture
suivante : c'est le reçu de la soirée.

**Les ventes en espèces encore en file se voient.** Ce que le tiroir doit
contenir est le chiffre du serveur, fait des ventes que le serveur a reçues.
Une vente en espèces faite hors ligne et pas encore envoyée est de l'argent
déjà dans le tiroir que ce chiffre ne compte pas : un comptage fait entre-temps
tombe juste au-dessus d'autant, et un tiroir honnête finit la soirée avec un
écart que personne ne sait expliquer. Tant qu'il y en a sur l'appareil, le
panneau le dit sous *Doit contenir* et sur l'écran de comptage, avant qu'on ne
compte : « 2 ventes en espèces faites sur cet appareil ne sont pas encore
arrivées au serveur (9,00 €) : le montant attendu ne les compte pas encore. »
Seules celles de cet appareil et de cet événement sont comptées : celles de
l'autre tablette du même tiroir sont sur l'autre tablette.

**Une entrée ou une sortie sans réponse repart sous la même clé.** Une
ouverture, un comptage ou une fermeture envoyés deux fois sont rattrapés par
l'état du tiroir — déjà ouvert, comptage dépassé —, pas un mouvement d'argent :
le second serait de l'argent sorti deux fois. Le mouvement est donc écrit sur
l'appareil avec sa clé avant de partir (`openpos.drawerMove.v1`) et la garde
jusqu'à ce que le serveur ait répondu pour lui, par l'écriture ou par un refus.
Sans réponse — réseau coupé, serveur en panne, appareil refusé, « pas
maintenant » —, le panneau rouvre dessus, même après une fermeture ou un
rechargement, avec le montant et le motif, et dit : « Ce mouvement a été envoyé
et le serveur n'a jamais répondu. Renvoyez-le : s'il avait été enregistré, il
ne le sera pas deux fois. » Retoucher le montant ou le motif ne change pas la
clé : si le premier envoi était arrivé, c'est lui que le serveur rend, et la
liste des mouvements le montre tel qu'il a été inscrit. Un mouvement à la
fois : une sortie envoyée pendant qu'une entrée attend prend sa place ; au-delà
d'une demi-heure, il n'est plus proposé. Jusqu'en 0.24, la clé ne survivait ni
à la fermeture du panneau ni à une retouche du motif, et une sortie renvoyée
après une réponse perdue s'inscrivait deux fois.

Jusqu'en 0.21.0, le comptage était à l'aveugle : l'attendu n'apparaissait
qu'une fois le compte enregistré. L'organisateur a demandé, en ouvrant sa
caisse sur 150 € et en vendant en espèces, de voir le montant du moment ; il
est affiché depuis 0.21.1. *Réglages* montre par ailleurs la recette de
l'événement, qui est autre chose : ce que l'événement a vendu, sans le fond ni
les entrées et sorties d'argent.

### Ce que le serveur refuse, et ce qu'il ne refuse jamais

- Une **vente en espèces** sur un appareil dont le tiroir est fermé est refusée
  avant que quoi que ce soit ne soit écrit (`drawer_closed`). Le panneau de
  paiement le dit dès qu'on choisit *Espèces*, avec un bouton qui ouvre le
  tiroir ; le client est encore devant le comptoir quand on revient au clavier.
  Une **consigne rendue** et l'**annulation** d'une vente en espèces sortent de
  l'argent du tiroir, et demandent donc le même tiroir ouvert.
- Un tiroir **ouvert un jour précédent** et jamais fermé est refusé de la même
  façon (`drawer_stale`) : l'argent qu'il contenait est parti depuis chez qui
  tient les comptes, et le fond de ce soir n'y a jamais été compté. La caisse
  propose de le **fermer sans compter**, puis d'ouvrir celui du soir. La
  journée de caisse commence à 6 h, comme le relevé : une soirée qui passe
  minuit reste une seule ouverture.
- Une **vente carte** n'est jamais refusée : son argent ne passe pas par le
  tiroir. Elle est rattachée à l'ouverture du soir, pour le rapport.
- Une vente **rejouée depuis la file hors ligne** n'est jamais refusée non plus :
  le client a payé. Elle est rattachée à l'ouverture qui tournait au moment où
  elle a été encaissée, même si ce tiroir a été fermé depuis ; en espèces, le
  rapport de cette soirée signale qu'elle est arrivée après le comptage. Hors
  ligne, l'app ne bloque donc pas les espèces : elle ne sait plus où en est le
  tiroir, et le serveur prendra la vente quoi qu'il arrive.

Une vente annulée depuis le back-office de pretix (§5bis) n'est rattachée à
aucun tiroir : personne n'y dit quelle caisse a rendu l'argent. Si le
remboursement sort d'un tiroir, l'inscrire en **sortie d'argent** sur la
caisse, avec le numéro de la commande en motif.

Deux tablettes sur un même tiroir passent chacune leur tour : toute écriture
dans le journal d'un tiroir verrouille sa ligne, et une vente en train de
s'écrire se termine avant qu'un comptage ou une fermeture ne fasse ses calculs.

### Ce que le tiroir devrait contenir

Jamais stocké, recalculé à chaque fois :

```
  fond de caisse
+ ventes en espèces
− annulations en espèces et consignes rendues
+ entrées d'argent
− sorties d'argent
```

Les ventes viennent du journal des ventes, où chacune porte son ouverture ; le
reste vient du journal du tiroir. Un total courant stocké serait un troisième
registre, et le premier à se tromper. Les ventes en mode test en sont exclues
et comptées à part, comme partout (§6.5).

### Ce qui n'est pas encore arrivé

L'attendu ne connaît que les ventes arrivées au serveur. Une vente en espèces
encaissée sans réseau est dans le tiroir, mais encore sur la tablette, et celui
qui compte ce tiroir en attendant trouve plus d'argent que prévu sans aucune
explication. La caisse le dit donc elle-même : elle envoie son état au serveur
(`status/`, §8) — combien de ventes elle garde, depuis quand, quand sa file est
passée pour la dernière fois, et sa version.

- La page *Appareils de caisse* l'affiche sur la ligne de l'appareil, en
  orange (« 3 ventes en attente depuis 21:14 », avec l'heure du rapport), et
  le dit en tête de page : avant de compter ce tiroir, remettre l'appareil en
  réseau et le laisser envoyer.
- Les pages des tiroirs le disent à côté de l'attendu — la liste, l'historique
  et le rapport de fermeture : « Pas encore dans ce montant, encore sur une
  caisse : Bar 1 — … ». Pour l'ouverture en cours, chaque appareil du tiroir
  qui garde des ventes ; pour une ouverture fermée, seulement celui dont les
  ventes peuvent y tomber (la plus ancienne encaissée avant la fermeture,
  signalée après l'ouverture).

Ce sont les mots de la caisse, sur son horloge à elle, et la page les donne
comme tels : un indice pour le comptage, pas un chiffre du compte. Une
tablette qui n'a jamais envoyé son état n'affiche rien, ce qui veut dire « on
ne sait pas », pas « rien n'attend ».

### Dans le back-office

*Open POS → Caisses espèces* liste les tiroirs, leurs appareils, l'ouverture en
cours avec ce que le tiroir **doit contenir** à cet instant, et la dernière
soirée fermée avec son écart ; les tiroirs archivés suivent, à part. Chaque
tiroir a son historique, soirée par soirée — l'ouverture en cours avec son
attendu du moment —, avec l'état de sa chaîne d'intégrité et un **Export CSV** :
une ligne par ouverture, recalculée plutôt que recopiée, pour qu'un export fait
le lendemain compte la vente rejouée le matin.

Chaque soirée a son **rapport de fermeture** : le fond, les ventes, les
annulations, les consignes rendues, les entrées et sorties, l'attendu, le
compté, l'écart, la carte à part, la recette par appareil et par caissier, les
événements dont les ventes y sont entrées, et chaque ligne du journal du tiroir,
premier comptage compris. Une vente arrivée après la fermeture y est signalée,
avec l'écart recalculé.

Une ouverture qu'une caisse a oublié de fermer se ferme depuis ce rapport, avec
le montant si quelqu'un a compté le tiroir, sans sinon. Le journal dit que la
fermeture vient du back-office, et de qui.

Créer, renommer, supprimer, archiver, réactiver et fermer demandent la permission des appareils
(`organizer.devices:write`). Lire les rapports est ouvert en plus à qui peut
lire les commandes de **tous** les événements de l'organisateur : une ouverture
mélange les ventes de tous les événements pour lesquels ses caisses ont vendu.

### Le journal du tiroir

`PosDrawerEntry` enregistre l'ouverture, les entrées, les sorties, chaque
comptage et la fermeture. En ajout seul, et chaîné par tiroir comme le journal
des ventes l'est par événement (§6.4) : un fond de caisse rabaissé après coup
ou un retrait qui disparaît, c'est exactement ce qu'un contrôle de caisse
cherche. Chaque ligne porte le montant, l'attendu au moment d'un comptage ou
d'une fermeture, les coupures comptées, le motif, qui l'a fait, depuis quel
appareil ou depuis le back-office, et une clé d'idempotence : une ouverture
renvoyée après une coupure réseau revient comme l'originale, sans ouvrir deux
fois.

## 5octies. Les factures par association

Une soirée organisée à plusieurs : une association vend les billets en ligne,
une autre tient la porte, une troisième le bar, et chacune tient sa propre
comptabilité, avec ses propres factures. pretix émet toutes les factures d'un
événement sous un seul nom, celui de ses réglages de facturation, dans une
seule numérotation. Le plugin fait émettre chaque facture par l'association qui
a reçu l'argent, à son nom et dans sa propre numérotation
([issuers.py](../pretix_openpos/issuers.py),
[associations.py](../pretix_openpos/associations.py)). Ce sont les factures de
pretix elles-mêmes : même PDF, mêmes avoirs, même place dans la commande et
dans son back-office.

Jusqu'à la 0.26.0, le plugin faisait à la place des *relevés* : une
répartition de la recette entre associations, et les virements entre elles,
sans toucher aux factures. La 0.27.0 les retire. L'association qui y comptait
les ventes en ligne d'un événement devient celle qui les facture.

### Mise en route

1. *Open POS → Associations*, dans le menu de l'organisateur : ajouter chaque
   association avec sa fiche — nom, adresse, code postal, ville, pays, SIRET,
   numéro de TVA si elle en a un, **préfixe des numéros** de ses factures et
   mentions de bas de page. L'écran demande le droit de modifier les réglages
   de l'organisateur, comme *Lecteurs de carte*. Une fiche sans adresse, code
   postal, ville, pays ou préfixe n'est pas prête : la liste dit ce qui manque,
   et l'argent de cette association est facturé au nom de l'événement en
   attendant.
2. Sur la même page, **Qui facture ce qui est encaissé sur place** :
   l'association titulaire du compte SumUp, et celle qui garde chaque tiroir.
3. Dans chaque événement, *Open POS → Factures par association* : l'association
   qui facture la **billetterie en ligne**, et, si l'événement doit repartir de
   1, sa **numérotation propre**. Le dire demande le droit de modifier les
   réglages de facturation de l'événement ; lire la page, celui de lire les
   commandes.
4. Pour que chaque billet pris en ligne ait sa facture, pretix doit la faire
   de lui-même : *Paramètres → Facturation → Générer des factures*, « après
   paiement », avec la boutique en ligne parmi les canaux. La page le rappelle
   tant que ce n'est pas le cas. Les ventes des caisses sont facturées par le
   plugin, comme avant (§5bis, *Les factures des ventes au guichet*).

Chaque changement est écrit dans l'historique de l'organisateur ou de
l'événement, avec l'avant et l'après.

### Qui facture quoi

- **La billetterie en ligne** : toute commande de l'événement qui ne vient pas
  d'une caisse — un billet payé par Stripe ou par tout autre moyen de paiement
  de la boutique — est facturée par l'association choisie sur la page de
  l'événement.
- **La carte sur place** : une vente carte d'une caisse, par l'association
  titulaire du compte SumUp, lecteur ou pas : c'est le seul compte sur lequel
  les caisses prennent des cartes.
- **Les espèces** : une vente en espèces, par l'association qui garde le tiroir
  ouvert sur la caisse au moment de la vente. Une caisse sans tiroir, ou un
  tiroir que personne ne garde, reste au nom de l'événement.
- Un **avoir** suit la facture qu'il annule : même association, même
  numérotation. Une nouvelle facture d'une commande déjà facturée par une
  association — une facture refaite après une modification — va à la même :
  c'est la même vente, et la refacturer ne change pas qui l'a encaissée.
- Ce qu'aucune association n'est prête à facturer l'est comme pretix l'a
  toujours fait : au nom de l'événement, dans sa numérotation. Rien n'est
  jamais bloqué : une erreur du plugin à ce moment est écrite dans le log, et
  la facture part au nom de l'événement.

### Ce que dit la facture

- En haut, le nom, l'adresse et le numéro de TVA de l'association, à la place
  de ceux des réglages de facturation de l'événement.
- En bas de chaque page, son SIRET puis ses mentions, à la place du bas de page
  de l'événement, qui est celui de l'émetteur de l'événement. Le SIRET n'est
  pas mis dans le champ « Tax ID » de pretix, que sa facture en français
  imprime comme un identifiant de TVA.
- Le logo, le texte d'introduction et le texte additionnel restent ceux des
  réglages de l'événement : à écrire sans nom d'association.
- Une facture régénérée depuis le back-office garde son association : pretix
  repart des réglages de l'événement, et le plugin remet l'association
  par-dessus.

### La numérotation

pretix numérote ses factures par préfixe, sur tout l'organisateur : deux
événements qui partagent un préfixe partagent une suite. Chaque association a le
sien, et ses factures se suivent donc d'un événement à l'autre — `PORT-00001` à
une soirée, `PORT-00002` à la suivante — sans trou, puisque pretix ne supprime
jamais une facture.

Un événement peut repartir de 1 : sa **numérotation propre**, par exemple
`SOIREE-`, se place après le préfixe de chaque association — `PORT-SOIREE-00001`
— et fait pour chacune une suite nouvelle. Mieux vaut la choisir avant la
première facture : celles déjà émises gardent leur numéro. Elle n'est pas
reprise quand on copie l'événement, qui continue alors la suite de chaque
association à moins qu'on lui en donne une.

Toujours des numéros, quel que soit le choix de l'événement entre numéros et
codes de commande pour ses propres factures, sur la longueur de compteur de
l'événement. Un préfixe peut contenir une date au format de pretix (`%Y`),
comme celui de l'événement. Un avoir prend la suite de la facture qu'il annule,
pas le préfixe des avoirs de l'événement. En mode test, `TEST-` est ajouté comme
pretix le fait, et la page laisse ces factures de côté.

Le préfixe d'une association est unique chez l'organisateur, et la fiche refuse
un préfixe sous lequel pretix a déjà numéroté des factures au nom de quelqu'un
d'autre : les numéros de l'association ne partiraient pas de 1. Changer le
préfixe d'une association fait partir ses factures suivantes sur une nouvelle
suite ; les précédentes gardent leur numéro.

### La page de l'événement

*Open POS → Factures par association* dit qui facture quoi, avec l'état de
chaque fiche, et la numérotation propre de l'événement, avec l'exemple du
numéro qu'elle donne. Puis toutes les factures de l'événement, par association
et par encaissement — billetterie en ligne, carte, espèces de chaque tiroir —,
avec le nombre de factures, d'avoirs et le total ; celles au nom de l'événement
viennent en dernier. Pour chaque association, **Liste (CSV)** : numéro, date,
facture ou avoir, commande, encaissement, tiroir, HT, TVA, TTC, en
point-virgule, montants avec un point, cellules de texte protégées contre les
formules comme l'export du journal (§7.2). Et **PDF (ZIP)** : tous ses PDF,
fabriqués au passage s'il en manque.

### Ce que ça ne fait pas

- **Une commande n'est facturée que par une association.** Un panier en ligne
  l'est en entier par celle de la billetterie en ligne, même s'il contient autre
  chose que des billets ; une vente de caisse, par celle qui a reçu son argent,
  billet ou bière. Partager une commande entre deux associations demanderait
  deux factures pour une commande, ce que pretix ne fait pas.
- **Plus de répartition ni de virements** : chaque association facture ce
  qu'elle a encaissé.
- Une association qui a émis une facture ne peut pas être supprimée, ni une
  encore citée — compte SumUp, tiroir, événement ; la page dit où elle l'est.

Côté données : la fiche de l'association (migration 0014), une table
`PosInvoiceIssuer` qui garde quelle association a émis quelle facture et pour
quel encaissement, deux réglages d'événement (`openpos_online_holder`, repris
de la 0.26.0, et `openpos_invoice_series`), un réglage d'organisateur
(`openpos_sumup_holder`) et la colonne `held_by` du tiroir. La migration 0014
retire les trois réglages de parts des relevés. Revenir à la 0.26.x laisse la
table et les colonnes en place sans les lire : les factures déjà émises gardent
leur numéro, les suivantes repartent au nom de l'événement, et les relevés
n'ont plus de parts.

---

## 6. Les garde-fous

### 6.1 Le serveur est seul maître des prix

`CheckoutSerializer` n'accepte **pas** de champ prix
([api/serializers.py](../pretix_openpos/api/serializers.py)). Une app trafiquée ou
simplement périmée ne peut pas vendre un billet à 40 € pour 4 €.

Deux exceptions, et elles sont étroites :

- **Une vente rejouée hors ligne** porte ses prix, parce que le client a déjà
  payé et que le serveur n'a plus à décider, seulement à constater (§5ter) —
  dans les bornes de ce qu'une caisse a pu produire : rien sous zéro hors
  consigne rendue, un motif seulement sur le produit des montants libres, et
  tout écart au tarif signalé.
- **Une ligne de montant libre** porte le sien, parce que c'est toute la
  fonction. Elle n'est acceptée que sur le produit unique désigné dans les
  réglages, seulement accompagnée d'un motif, et seulement au-dessus de zéro ;
  sur n'importe quel autre produit c'est un 400 (§5quater). Une caisse
  compromise ne peut donc rien vendre d'autre que ce produit-là, et jamais un
  billet à 10 centimes avec une note explicative.

Le retour de consigne, lui, n'en est pas une : la caisse dit qu'une ligne est un
retour, le serveur en tire le prix du produit et le passe en négatif.

### 6.2 …mais il ne peut pas facturer autre chose que ce qui a été annoncé

Corollaire du point précédent : le serveur pourrait silencieusement encaisser un
montant différent de celui que l'opérateur vient d'énoncer, après une
modification de prix dans le back-office. D'où `expected_total` : la caisse dit
ce qu'elle a affiché, et un écart devient un **refus avant tout mouvement
d'argent**. L'app recharge alors le catalogue, re-tarife le panier sur place, et
le panneau de paiement reste ouvert avec le nouveau montant.

Le catalogue se rafraîchit d'ailleurs tout seul **toutes les 60 s et au retour au
premier plan** — mais uniquement quand la caisse est au repos (panier vide, pas de
paiement en cours, pas d'écran de fin). Recharger les prix sous un
panier qu'on est en train de lire à un client, c'est exactement comme ça qu'on
annonce un montant et qu'on en encaisse un autre. Scanner ouvert, seule la
configuration est relue — la version du serveur et les listes de la porte (§2.6,
*Une nouvelle version*) — et la grille, invisible dessous, l'est en y revenant.

### 6.2bis Les séries : la caisse vend la date du soir

Un événement pretix peut être une **série** : une même configuration, plusieurs
dates, chacune avec son quota et éventuellement son prix. pretix refuse toute
ligne de commande qui ne nomme pas une date — et la caisse n'en envoyait aucune.
Le catalogue se chargeait proprement, en affichant cent places restantes, et la
première vente revenait en « Le produit “Entrée” n'est pas rattaché à un
quota », au moment du paiement, devant le client. Le message désigne la mauvaise
cause : le produit est bien rattaché à un quota, mais pas à une date.

La caisse n'envoie toujours pas de date. Elle n'envoie pas de prix non plus, et
pour la même raison : la personne qui tient la caisse a une file devant elle et
n'a pas à choisir l'un ou l'autre dans une liste entre deux clients. Le serveur
décide, à l'horloge :

- La date **déjà commencée et pas terminée** l'emporte — c'est celle pour
  laquelle la file est là. Si deux se chevauchent, la plus récemment commencée.
- Sinon la **prochaine de la soirée** : une porte vend avant d'ouvrir.
- « La soirée » est la journée de caisse habituelle, six heures du matin à six
  heures le lendemain. Une porte qui vend encore à une heure vend pour la
  soirée en cours, pas pour la suivante. Une date sans heure de fin — le cas le
  plus courant — court jusqu'à la fin de sa propre nuit, pas jusqu'à l'instant
  où elle commence.
- **Rien de programmé** : la caisse le dit au catalogue, à l'installation, et
  refuse de s'ouvrir sur son cache. Vendre depuis le catalogue de la semaine
  dernière ramènerait exactement le bug d'origine, découvert au paiement.

Deux exceptions, toutes deux du côté de l'argent déjà encaissé. Une vente
**rejouée** est rattachée à la soirée où elle a été encaissée, pas à celle où
elle arrive : une caisse coupée rend ses ventes quand elle retrouve le réseau,
ce qui peut être le lendemain matin. Et une vente déjà payée n'est **jamais**
refusée faute de date : refuser ne rend pas l'argent, ça ne fait qu'échouer la
vente hors de pretix. La date la plus proche est utilisée — c'est une
approximation, et une approximation qu'on peut corriger vaut mieux qu'une vente
introuvable.

L'ordre de résolution est celui de pretix, sans rien par-dessus : prix de la
date, puis prix de la variante, puis prix du produit. Une série tarifée soirée
par soirée est donc vendue au prix de la soirée en cours, à la caisse comme dans
la boutique. La date vendue est écrite sur chaque ligne du journal, avec son nom
du moment.

### 6.3 L'idempotence

La clé est frappée à l'ouverture du panneau de paiement et réutilisée pour chaque
tentative. Elle est unique par événement en base. Un réseau capricieux ou un
double appui ne peuvent donc pas vendre deux fois les mêmes billets : la seconde
requête retrouve la vente et renvoie la commande d'origine avec `replayed: true`.

C'est la façon la plus courante pour une caisse maison de perdre de l'argent.

**La clé est lue avant tout le reste.** Une requête dont la clé est déjà au
journal reçoit la vente enregistrée, quoi que dise le reste de son corps : le
tarif a pu bouger depuis, la dernière place a pu partir avec cette vente-là, la
date être passée. Jugée d'abord, une nouvelle tentative d'une vente passée
pouvait revenir *refusée* — et la personne en caisse, lisant « refusé »,
encaissait une deuxième fois. Seule une clé absente ou malformée reste un 400 :
il n'y a alors rien à chercher.

**Deux tentatives qui se chevauchent n'en font qu'une.** La recherche de la clé
ne dit que « personne n'a *fini* cette vente ». Deux tentatives parties en même
temps — une requête expirée côté app pendant que le serveur travaillait encore,
des interrogations qui s'empilent derrière un SumUp lent et confirment deux
fois — passaient toutes deux, et chacune créait sa commande : la seconde restait,
payée, billet compris, sans ligne de journal. Désormais la transaction qui écrit
commence par un verrou consultatif PostgreSQL sur la clé
(`pg_advisory_xact_lock`, de portée transaction, dans un espace de clés distinct
de ceux de pretix) puis relit : la seconde attend que la première ait fini, la
trouve, et répond le rejeu sans avoir rien écrit — pas même le contrôle de quota,
qui aurait refusé un client payé parce que la première venait de prendre la
dernière place. Une tentative qui attend plus de 5 s reçoit un **503
`sale_in_progress`** (avec `Retry-After`) : l'app renvoie tout 5xx sous la même
clé, et ce renvoi est un rejeu. Filet de sécurité, sur toute base : si le journal
trouve malgré tout la clé prise par une autre transaction, la commande que cette
tentative venait de créer est annulée avec elle et la réponse est le rejeu. La
même règle vaut pour la ligne de consigne rendue (sa clé est celle de la vente
suivie de `:refund`, d'où le refus d'une clé qui finirait ainsi).

La traîne — facture, pointages — tourne sous un verrou sur la commande, et ne
refait que ce qui manque : le rejeu qui la termine en même temps que la première
tentative ne produit ni seconde facture ni seconde entrée. La première tentative
annonce toujours combien de billets de la commande sont entrés, qui que ce soit
qui les ait pointés ; un rejeu annonce ce qu'il a lui-même pointé.

La même clé couvre le paiement sur le lecteur, et c'est encore plus nécessaire
là : le *reader checkout* de SumUp n'a aucune idempotence à lui, donc un
deuxième appel démarre un deuxième paiement. `terminal/start` retrouve le
paiement en cours au lieu de solliciter le lecteur une seconde fois. Une
tentative refusée, en revanche, se rejoue sous une **clé neuve** : la clé
dépensée porte le refus, et la réutiliser ne ferait que le retrouver.

### 6.3bis Le panier épinglé

Le serveur tarife le panier au moment où il le met sur le lecteur, et garde ce
qu'il a tarifé. La commande est construite depuis cette copie, pas depuis ce que
l'app renvoie ensuite. C'est ce qui rend impossible qu'une carte paie un montant
et qu'une commande en dise un autre — par un tarif modifié entre les deux, ou
par une app qui enverrait deux paniers différents.

Le contrôle `expected_total` du §6.2 ne s'applique d'ailleurs pas à ces
ventes-là : les deux montants sont le même par construction, et refuser laisserait
une carte débitée sans commande derrière — ce qui coûte plus cher qu'un chiffre
qui ne correspond pas.

### 6.4 Le journal chaîné

Chaque ligne stocke le hash de la précédente. Modifier une vente ancienne
invalide le hash de toutes les suivantes, et `PosSale.verify_chain()` désigne la
première ligne qui ne tombe plus juste. Le résultat est affiché en haut de
l'écran *Ventes* : une chaîne cassée est visible, pas silencieusement acceptée.

Le hash porte sur : `seq`, événement, date, série du device, caissier, code de
commande, type de paiement, total, reçu, rendu, positions, hash précédent — puis,
par version : `testmode` (v2), `kind`, `cancels_seq` et `reason` (v3, tout ce qui
distingue un contre-passage d'une vente), `offline` (v4), `drawer_session` (v5,
l'ouverture de caisse où l'argent est entré). `device_name` n'est
**pas** haché : c'est la série qui identifie une caisse, le nom n'est qu'un
libellé de rapport.

**Pourquoi `hash_version`.** Une chaîne de hachage ne s'étend pas sur place :
ajouter un champ à la charge hachée invaliderait toutes les lignes écrites avant,
et `verify_chain()` signalerait une falsification sur un journal intact. La charge
est donc versionnée, chaque ligne mémorise sa version, et la vérification rejoue
la forme sous laquelle la ligne a réellement été hachée.

**Deux vérifications, et elles ne disent pas la même chose.** L'écran *Ventes*
repart du dernier point vérifié, gardé en cache, pour ne pas re-hacher tout un
festival à chaque ouverture de page : il répond donc à « le journal a-t-il tenu
depuis la dernière fois qu'on l'a regardé ? ». Ce qui est *derrière* ce point
n'est pas réexaminé, et un point de reprise qui ne correspond plus n'est pas
traité comme une falsification — un cache s'évince au redémarrage, et une alarme
qui sonne à chaque retour de Redis est une alarme que plus personne n'écoute.
L'audit qui ne rate rien est le parcours complet depuis la première ligne :

```bash
python -m pretix openpos_verify_journal              # tous les événements, et tous les tiroirs
python -m pretix openpos_verify_journal --event org/slug
```

C'est celui à mettre dans un cron, et celui à lancer le jour où quelqu'un doute
du journal. Sans `--event`, il parcourt aussi le journal de chaque caisse
espèces (§5septies), chaîné de la même façon, par tiroir ; la page d'un tiroir,
elle, le vérifie en entier à chaque affichage, puisqu'il ne compte que quelques
lignes par soirée.

### 6.5 Le mode test ne se mélange pas à la recette

`testmode` est enregistré **au moment de l'écriture**, pas lu depuis la commande —
parce que c'est précisément la commande qui disparaît : désactiver le mode test
propose de supprimer toutes les commandes de test, ce qui laisserait la ligne de
journal orpheline. Déduire « orpheline = test » après coup ferait silencieusement
sortir des recettes une vraie commande supprimée à la main, soit exactement ce
qu'un journal en ajout seul existe pour empêcher.

Conséquence : les ventes de test restent dans le journal, sont **exclues** de
la recette sur laquelle on compte le tiroir, et sont affichées sur une ligne à
part.

### 6.6 La surface d'attaque du token

Voir §2.3. En complément : le token est dans `localStorage`, l'app se dépaire
depuis *Réglages* (bouton rouge, avec la série affichée), et le device se révoque
côté organisateur — la tablette affiche alors le refus au prochain chargement,
avec *Dépairer* à portée de main ; elle ne s'efface jamais toute seule (§4.1).

---

## 7. Au quotidien

### 7.0 Avant la soirée

Une liste courte, à faire la veille ou l'après-midi même, dans cet ordre. Chaque
ligne est là parce que son absence coûte cher une fois la porte ouverte.

**Les tablettes**

1. Chaque tablette est **chargée**, et branchée si la soirée dépasse quatre
   heures. Une caisse qui s'éteint emporte sa file d'attente hors ligne.
2. Chaque tablette ouvre la caisse **depuis l'écran d'accueil**, pas depuis un
   onglet. L'app refuse de vendre dans un onglet ; c'est délibéré, une barre
   d'adresse au-dessus du panier et un geste de rafraîchissement en travers,
   c'est une vente perdue.
3. Le **nom de l'événement**, en haut de l'écran, est celui de ce soir, sur
   chaque appareil. L'app reste sur le dernier événement choisi, même passé :
   une caisse oubliée sur la soirée d'avant en propose encore les produits, et
   y inscrit ses ventes. On en change dans *Réglages → Événement*, ce qui vide
   le panier.
4. Chaque iPhone et chaque iPad est en **iOS / iPadOS 18.4 ou plus récent**
   (*Réglages → Général → Informations*). Avant 18.4, une app ouverte depuis
   l'écran d'accueil ne sait pas garder l'écran allumé (bogue WebKit 254545) :
   il s'éteint au bout du délai de verrouillage automatique, en pleine file, et
   la caméra de la porte s'arrête avec lui — sans que l'app puisse s'en rendre
   compte. Un appareil qui ne peut pas être mis à jour : *Réglages → Luminosité
   et affichage → Verrouillage automatique* sur **Jamais** pour la soirée, et
   branché si possible.
5. Le **nom du caissier** est renseigné dans les réglages de chaque tablette. Il
   part avec chaque vente et c'est ce qui rend la recette ventilable en fin de
   soirée.
6. Le **rôle** de chaque appareil est le bon dans *Open POS → Appareils de
   caisse* : caisse pour le bar, porte pour l'entrée. Un appareil sans rôle fait
   les deux, ce qui convient à une petite soirée et pas à un bar qui bouscule.
7. Faire **une vente en mode test** sur chaque tablette, puis l'annuler. C'est
   le seul moyen de savoir que le token est encore valide, que l'événement est
   joignable et que l'écran répond. Le mode test ne se mélange pas à la recette.
   *Appareils de caisse* dit ensuite, sous chaque tablette, un **dernier
   contact** de quelques minutes.

**Le lecteur de carte**

8. *Open POS → Lecteurs de carte* : le lecteur est **Appairé** et, dans la
   colonne *En ce moment*, **Prêt** — ce que disent aussi les *Réglages* de la
   caisse qui le pilote. « Inconnu » veut dire que le lecteur est
   trop ancien pour répondre à cette question et non qu'il est éteint ; « Hors
   ligne » veut dire qu'il l'est vraiment ; « Mise à jour en cours » veut dire
   attendre qu'il ait fini.
9. La **batterie** affichée est suffisante, ou le lecteur est sur son socle.
10. Si un lecteur affiche **Encaissement en cours** alors que personne
    n'encaisse, presser **Effacer son écran** : il reste bloqué d'une soirée à
    l'autre sinon, et refuse le premier paiement de la vôtre.
11. Faire **un aller-retour à un euro** : une vente carte, puis son annulation.
    C'est le seul test qui prouve la chaîne entière, du panier jusqu'au
    remboursement.

**Le serveur**

12. *Open POS → Ventes* : la chaîne du journal ne signale rien, et la section
    **Paiements carte sans vente** est vide. Si elle ne l'est pas, régler ces
    lignes avant d'en ajouter de nouvelles.
13. Les **prix des produits** dans pretix sont ceux de ce soir. Un prix modifié
    pendant une vente est géré, mais c'est une seconde de flottement devant un
    client.

**Les caisses espèces**

14. *Open POS → Caisses espèces* : aucun tiroir n'est resté ouvert depuis une
    soirée précédente. S'il y en a un, le fermer depuis son rapport, avec le
    montant si quelqu'un a compté le tiroir, sans sinon — ou le laisser faire à
    la caisse, qui le proposera.
15. Juste avant l'ouverture des portes, sur un appareil de chaque tiroir :
    compter le fond et **ouvrir la caisse**. Une fois par tiroir ; les autres
    appareils du même tiroir le voient ouvert dans la minute, ou dès qu'on
    touche leur bandeau.

Et en fin de soirée, avant de compter un tiroir : aucune caisse de ce tiroir ne
dit garder de ventes pas encore envoyées (en orange sur *Appareils de caisse*
et à côté de l'attendu du tiroir, §5septies). S'il y en a, remettre la tablette
en réseau et la laisser les envoyer : sinon le tiroir compté dépasse l'attendu
de leur montant, sans que rien ne l'explique.

### 7.0bis Si SumUp tombe en pleine soirée

Ça arrive, et la réponse tient en une ligne : **les espèces continuent**. La
caisse ne dépend de SumUp que pour la carte.

- Le lecteur refuse ou ne répond plus : encaisser en espèces. La caisse propose
  le choix à chaque vente, rien n'est à reconfigurer.
- Si la panne dure, retirer le lecteur de la caisse dans *Open POS → Appareils
  de caisse* (mettre son lecteur à **Aucun**). Cette caisse revient aux
  paiements carte saisis à la main : quelqu'un prend la carte dans l'application
  SumUp Paiements et le signale à la caisse. **Attention**, un lecteur piloté par
  l'API Cloud est détaché de cette application — ce repli suppose un second
  moyen d'encaisser, pas le même lecteur.
- Un paiement resté en l'air apparaîtra dans *Ventes → Paiements carte sans
  vente*. Ne pas réencaisser avant d'avoir vérifié dans SumUp si la carte a été
  débitée.
- Ce qui ne marche pas : faire payer deux fois « au cas où ». SumUp ne rembourse
  que contre une transaction existante, et un client qui a payé deux fois
  attendra deux remboursements.

### 7.1 Sur la caisse

*Réglages* (⚙) contient :

- le **choix de l'événement**, si le device en voit plusieurs ;
- sur une caisse à qui un lecteur est attribué, l'**état du lecteur** :
  prêt, paiement en cours, mise à jour ou hors ligne, avec sa batterie et son
  réseau (4G ou Wi-Fi), et *Actualiser* pour redemander (§5quinquies) ;
- le **nom du caissier**, mémorisé sur l'appareil, joint à chaque vente ;
- l'**apparence** : *Système*, *Clair* ou *Sombre*. Par défaut la caisse suit la
  tablette. Le sombre n'éblouit pas dans une salle peu éclairée, le clair reste
  lisible dehors en plein jour, et une tablette réglée sur bascule automatique
  passera d'elle-même au sombre au coucher du soleil. Le choix est mémorisé par
  appareil, écrit sur `<html data-theme>` ; les deux palettes sont des jeux de
  variables CSS, donc changer d'avis ne coûte pas un rendu ;
- la **recette de l'événement** : ventes, espèces, carte et total, pour cet
  appareil et pour tous les appareils, et le bouton **Détail de la recette**.
  Elle reste entière sur un appareil rattaché à une caisse espèces : c'est ce
  que l'événement a vendu, pas ce que le tiroir doit contenir, qui s'affiche
  dans le panneau de la caisse espèces tant qu'elle est ouverte (§5septies) ;
- *Recharger le catalogue* et *Dépairer*. Le rechargement tourne jusqu'à la
  réponse et ne ferme les réglages qu'une fois le catalogue revenu ; s'il n'a
  pas pu l'être, les réglages restent ouverts et le disent, et la caisse garde
  celui qu'elle avait. Dépairer révoque aussi l'appareil dans pretix,
  comme pretix le demande à toute app qui retire un appareil (`/device/revoke`) :
  il passe *révoqué* dans la liste des appareils de l'organisateur au lieu d'y
  rester actif avec un token valable que plus personne ne détient. Sans réseau
  à ce moment-là, la caisse le fait dès qu'elle le retrouve.

**La recette est celle de l'événement**, plus celle de la journée. Jusqu'à la
0.18, l'écran s'appelait « Recette du jour » et comptait depuis 6 h du matin ;
mais la question qu'on pose en fermant est ce que la soirée a rapporté, et la
soirée, c'est l'événement, même quand il traverse minuit ou dure trois soirs.
Dans une **série**, c'est la date que la caisse vend ce soir, choisie comme pour
chaque vente (le lendemain matin, quand plus rien n'est en vente, la plus
proche), et nommée sous le titre. Une annulation recopie les lignes de la vente
qu'elle annule, donc elle retombe sur la date de cette vente : corriger la
commande de la semaine dernière corrige la recette de la semaine dernière, pas
celle de ce soir.

Le **détail** s'ouvre par-dessus les réglages, sur une colonne au téléphone et
sur deux à la tablette en paysage :

- en tête, le total, les espèces et la carte, avec le nombre de ventes ;
- **par produit**, sous leur catégorie et dans l'ordre de la boutique, avec
  quantité et montant. Les annulations sont déjà déduites de chaque ligne, et un
  produit dont toutes les ventes ont été annulées n'apparaît pas ;
- les **consignes à part** : prises, rendues et solde. Une consigne n'est pas une
  vente, c'est de l'argent dû à qui rapporte le gobelet ;
- **par appareil**, le plus gros en tête, celui qu'on tient marqué, le
  back-office en dernier : les annulations faites dans pretix y tombent (voir
  *Une vente annulée depuis pretix*), et la ligne de la caisse reste ce que son
  tiroir contient ;
- **par soirée**, seulement quand l'événement en a eu plusieurs, une soirée
  allant de 6 h à 6 h le lendemain ;
- ce que les chiffres ne disent pas seuls : combien de ventes ont été annulées
  et pour combien, ce qui est passé en mode test (compté nulle part), et les
  ventes encore en file hors ligne avec leur montant en espèces — la recette
  affichée ne les compte pas encore, et le tiroir, si.

Chaque euro du total est dans une seule ligne du détail : un produit, les
consignes, ou, pour une écriture sans lignes, une phrase qui le dit. Les
sections tombent donc toujours juste sur le total. Le calcul
([takings.py](../pretix_openpos/takings.py)) est le même que celui de la page
*Ventes* du back-office, si bien que les deux ne peuvent pas se contredire.

**Le panier survit à un rechargement.** iOS tue une application web mise en
arrière-plan, une tablette redémarre, quelqu'un tire pour rafraîchir. Le panier
est recopié sur le disque au fur et à mesure et restauré au démarrage suivant.
L'**avoir** compte le plus : tant que la vente corrigée n'est pas enregistrée,
il n'existe nulle part ailleurs que sur la tablette, et c'est de l'argent dû à
quelqu'un qui est devant le comptoir. Un **paiement** en route au moment du
rechargement survit aussi, avec son panier et sa clé : la caisse le reprend là
où il en était au lieu de le refaire (§4.1, et §5quinquies pour le lecteur).

C'est aussi pour ça qu'il expire au bout d'une demi-heure. Restaurer un avoir
périmé déduirait du total du client suivant de l'argent qui appartient à
quelqu'un parti depuis une heure — de l'argent qui sort vraiment du tiroir —
alors que perdre un avoir récent coûte un détour par l'historique. Les deux
erreurs n'ont pas la même taille. Un panier restauré est par ailleurs
retarifé sur le catalogue en vigueur avant d'être lu à voix haute.

Vider un panier qui porte un avoir demande confirmation. Seulement dans ce cas :
un panier de consommations se resaisit en dix secondes, et une confirmation à
chaque *Vider* est une confirmation que plus personne ne lit à la troisième.

Sans caisse espèces, c'est tout ce que la caisse offre pour rapprocher le
tiroir en fin de soirée : ce que l'événement a encaissé. Le fond de caisse, les
entrées et sorties d'argent, ce que le tiroir doit contenir, le comptage et le
rapport de fermeture viennent avec la caisse espèces (§5septies), qu'on active
en rattachant l'appareil à un tiroir.

### 7.2 Dans le back-office

*Open POS → Ventes* affiche le journal (100 lignes par page, plus récent
d'abord), les recettes **ventilées par caisse et par caissier**, le total, la
ligne mode test séparée, le **détail par produit** — le même que sur la caisse :
par catégorie, consignes à part, annulations déduites — et l'état de la chaîne
d'intégrité. Le bouton
**Export CSV** télécharge le journal entier — une ligne par écriture, avoirs
compris — pour la personne qui tient les comptes ; les recettes se recalculent
depuis ce fichier, c'est le but.

Un nom de caissier, un motif, un nom de caisse ou de tiroir est saisi par
quelqu'un, et un tableur exécute comme une formule une cellule qui commence par
`=`, `+`, `-`, `@`, une tabulation ou un retour chariot (`=HYPERLINK(…)`, ou
pire sur un vieil Excel). Ces cellules-là partent donc précédées d'une
apostrophe, la marque « texte, pas formule » des tableurs, qui reste visible.
Les montants et les nombres partent tels quels, négatifs compris : `-10.00`
reste un nombre qu'une colonne additionne. L'export d'un tiroir suit la même
règle.

**Une soirée à la fois.** Deux champs de date en haut de la page réduisent le
journal *et* les recettes à l'intervalle demandé, et le bouton Export CSV
emporte le même intervalle — un export qui rendrait tout pendant que l'écran
montre une soirée est le piège coûteux, puisque la personne qui l'ouvre est en
train de rapprocher une caisse et n'a aucun moyen de s'en apercevoir.

L'unité est la **soirée**, pas la journée civile : elle commence à six heures du
matin et court jusqu'à six heures le lendemain. `Du 19/09 au 19/09` donne donc
toute la soirée du samedi 19, petites heures comprises. Découper à minuit
couperait chaque événement de ce système en deux moitiés qui ne répondent à
rien. Les deux bornes sont facultatives, et une date illisible ou un intervalle
à l'envers est dit à l'écran plutôt que silencieusement ignoré : un filtre qui
ne fait rien sans le dire est pire que pas de filtre.

Deux blocs ne suivent jamais ce filtre, exprès : la vérification d'intégrité et
les paiements carte sans vente. La chaîne traverse le journal entier, donc en
contrôler une tranche laisserait une page affichant une soirée déclarer le
journal sain alors que l'écriture cassée est juste en dehors de la fenêtre ; et
un débit orphelin a d'autant plus besoin d'être vu qu'il date d'avant.

La page vérifie la chaîne depuis un point de contrôle plutôt que de re-hacher
tout le journal à chaque affichage ; l'audit intégral, depuis la première
écriture, se lance avec `python -m pretix openpos_verify_journal` (une ligne
par événement, code de sortie non nul si une chaîne ne colle pas). À lancer
chaque nuit, par cron ou par un CronJob selon l'hébergement, parce qu'une chaîne
cassée découverte le jour où quelqu'un doute du journal est découverte trop
tard.

**Paiements carte sans vente.** La même page liste les paiements posés sur un
lecteur sans qu'aucune vente n'ait jamais été enregistrée en face. C'est la seule
chose que le journal ne peut pas montrer par construction : la recette est
recalculée depuis lui, donc un débit qui ne l'a jamais atteint est absent de
chaque chiffre plutôt que faux dans l'un d'eux, et le seul autre endroit où cette
transaction existe est le tableau de bord SumUp.

Deux formes du même problème :

- **Débité** : SumUp dit que le paiement est passé et pretix n'en sait rien. Une
  carte a été débitée. Il faut soit rembourser dans SumUp, soit ressaisir la
  vente.
- **Toujours en attente** : la caisse a cessé d'interroger — batterie, chute,
  navigateur fermé — longtemps après que quiconque puisse être encore au
  comptoir. Vérifier dans SumUp si la carte est passée avant de faire l'un ou
  l'autre.

Seule une **vente carte** règle un paiement du lecteur. Une caisse qui
abandonnait le lecteur et prenait des espèces le faisait sous la même clé : la
vente en espèces passait pour le règlement du paiement carte, et le débit arrivé
ensuite disparaissait de la seule liste qui pouvait le montrer. Jusqu'à la
0.24.2, n'importe quelle écriture portant la clé comptait.

Les refus et les paiements déjà remboursés n'y figurent pas : la section est vide
une soirée ordinaire, et veut donc dire quelque chose quand elle ne l'est pas.
Elle est en lecture seule, délibérément — quoi faire de l'une de ces lignes est
une décision, pas quelque chose qu'un chargement de page doit trancher.

**Vendu à un prix qui avait changé.** Une vente encaissée pendant que la caisse
était coupée a été tarifée depuis le catalogue qu'elle avait en cache, et le
client a payé ce montant-là. La commande est donc créée à ce qui a réellement
été encaissé — facturer une somme que personne n'a versée serait pire — et
l'écart est reporté plutôt que lissé. Une section de la page Ventes le liste
pour l'intervalle affiché, ligne par ligne, avec le total de l'écart : c'est de
l'argent réel, présent dans la caisse et absent du tarif. L'export CSV porte les
deux mêmes colonnes, `tariff_total` et `off_tariff`, vides sur toutes les autres
lignes — un tableur peut donc les sommer sans lire la colonne des positions à
l'œil.

Le même écart est écrit dans l'historique de la commande elle-même, qui est
l'endroit où l'on regarde quand une seule commande ne colle pas au tarif deux
jours après. Auparavant le panneau de resynchronisation de la caisse était le
seul endroit où la chose était dite, une fois, à qui tenait la tablette.

**L'historique en clair.** Tout ce que le plugin écrit dans l'historique pretix
s'affiche en toutes lettres, et dit ce qui a changé plutôt que combien de choses
ont changé : « Bière : 3,50 € → 4,00 € » plutôt que « 6 produits modifiés ». Les
deux côtés de chaque changement et les noms sont recopiés dans l'entrée au
moment où elle est écrite, puisqu'un produit renommé ou supprimé la saison
suivante laisserait l'entrée pointer vers rien. La clé API SumUp n'y figure
jamais : seuls les noms des champs modifiés sont enregistrés, ce qui est
précisément la raison pour laquelle l'écran des réglages SumUp n'utilise pas
celui de pretix — ce dernier écrit la *valeur* de chaque champ modifié dans
l'historique.

Les entrées écrites sur l'organisateur — rôles des appareils, compte SumUp,
lecteurs appairés, libérés ou retirés — ne passent pas par le même chemin que
celles d'un événement ([logdisplay.py](../pretix_openpos/logdisplay.py) dit
pourquoi). De la 0.12.0 à la 0.15.1, elles passaient par le même, et la page
*Journaux de l'organisateur* (*Voir le journal complet*, sous l'historique des
modifications de l'organisateur) répondait par une erreur 500 dès que l'une
d'elles s'y trouvait, c'est-à-dire dès qu'on avait enregistré l'écran des
appareils ou réglé un lecteur. Rien n'était perdu : les entrées étaient en base,
et la 0.15.2 les affiche.

**Remboursements carte refusés par SumUp.** Une annulation de vente carte demande
le remboursement par API, et le réseau peut répondre non : transaction déjà
remboursée, plafond, lecteur disparu depuis. La caisse le dit en rouge, une fois,
à la personne qui a appuyé — pendant qu'on annonce au client que l'annulation est
passée. L'argent est toujours sur sa carte. Cette section est la liste qui
manquait, avec la référence SumUp pour la retrouver dans le tableau de bord ;
l'annulation, elle, tient, et pretix ne réessaie pas de lui-même. Comme les
paiements carte sans vente, elle ignore le filtre par soirée : une dette envers un
client ne cesse pas de compter parce que l'écran montre une autre soirée.

**Les caisses espèces** ont leur propre écran, *Open POS → Caisses espèces* :
chaque tiroir, chaque soirée, et le rapport de fermeture de chacune, avec
l'écart sur lequel elle a fermé (§5septies). C'est là, et plus sur *Ventes*,
qu'on rapproche un tiroir qui en a un.

Les commandes elles-mêmes sont des commandes pretix ordinaires : elles
apparaissent dans les listes, les exports et les rapports habituels, sur le canal
Open POS, avec la répartition espèces/carte. Le bloc de paiement de la page de
commande affiche le caissier, la série de la caisse, le montant reçu, le rendu et
le numéro de séquence du journal.

---

## 8. Référence API

Base : `/api/v1`. Authentification : `Authorization: Device <token>`.

| Méthode | Chemin | Rôle |
|---|---|---|
| `POST` | `/device/initialize` | Appairage (endpoint pretix natif) |
| `POST` | `/device/update` | Version et système du device, quand ils ont changé depuis le dernier envoi (endpoint pretix natif) |
| `GET` | `/organizers/<org>/openpos/` | Événements de cette caisse : `results`, ceux où elle peut vendre ; `unavailable`, ceux qu'elle atteint sans pouvoir y vendre, avec `reason` (`plugin_disabled`) |
| `POST` | `/organizers/<org>/openpos/status/` | Ce que l'app dit d'elle-même : ventes gardées sans avoir pu les envoyer, depuis quand, dernière synchronisation, version ; répond l'heure du serveur |
| `GET` | `/organizers/<org>/events/<ev>/openpos/config/` | Événement, device, listes de contrôle, produits d'admission, coupures, boutons montant libre et consigne, heure du serveur (`server_time`, ISO 8601 en UTC) |
| `GET` | `…/openpos/catalog/` | Catalogue par catégorie, prix, stock restant |
| `POST` | `…/openpos/checkout/` | Encaissement |
| `GET` | `…/openpos/summary/` | Recette de l'événement (d'une date, dans une série) : total, par produit, consignes, par appareil, par soirée |
| `GET` | `…/openpos/attendance/?list=<id>` | Présents sur place, sur une liste de contrôle ; scans de l'événement, par appareil (`scans`) |
| `GET` | `…/openpos/history/` | Journal de l'événement, **de cette caisse seule** (100 dernières, `truncated` si tronqué) |
| `POST` | `…/openpos/cancel/` | Annule une vente de cette caisse (avoir + remboursement + contrepassation) |
| `POST` | `…/openpos/terminal/start/` | Met le panier sur le lecteur de cette caisse |
| `GET` | `…/openpos/terminal/status/?idempotency_key=<clé>` | Où en est ce paiement lecteur : `status`, `amount`, `currency`, `failure`, et `sumup_unreachable` (SumUp n'a pas pu être interrogé ; même forme pour `terminal/start` et `terminal/cancel`) |
| `POST` | `…/openpos/terminal/cancel/` | Retire le panier du lecteur |
| `GET` | `…/openpos/terminal/reader/` | Ce que le lecteur de cette caisse dit de lui-même, demandé à SumUp sur le moment : `reader` (`status`, `state`, `battery`, `connection`, `firmware`, `last_activity`), ou `null` avec `reason` (`not_configured`, `no_answer`) |
| `GET` | `…/openpos/drawer/` | La caisse espèces de cet appareil : ouverte ou non, fond, entrées et sorties, dernier comptage, et ce qu'elle doit contenir maintenant (`expected`, avec `cash_sales`, `cash_returned`, `cash_in`, `cash_out`) |
| `POST` | `…/openpos/drawer/open/` | Ouvre la caisse sur le fond compté (`amount`, `denominations` facultatif) |
| `POST` | `…/openpos/drawer/movement/` | Entrée (`in`) ou sortie (`out`) d'argent, avec son motif |
| `POST` | `…/openpos/drawer/count/` | Comptage, répondu avec l'attendu et l'écart |
| `POST` | `…/openpos/drawer/close/` | Ferme sur un comptage encore à jour (`count_seq`), ou sans comptage (`uncounted`) une caisse ouverte un jour précédent |
| `POST` | `/organizers/<org>/checkinrpc/redeem/` | Pointage (endpoint pretix natif) |
| `GET` | `/organizers/<org>/checkinrpc/search/` | Recherche de participant (natif) ; chaque `search` d'au moins trois caractères hors espaces, sinon 403 |
| `POST` | `…/checkinlists/<id>/failed_checkins/` | Refus donné hors ligne par une version d'avant la 0.30, envoyé à la reprise (natif) |

Tout appel sur un événement où le plugin n'est pas activé est refusé en 403, quel
que soit l'accès du device : c'est ce qui empêche une app périmée de vendre sur
un événement pour lequel l'organisateur n'a jamais ouvert de caisse.

Chaque appel d'un appareil à un endpoint Open POS, celui des événements compris,
note l'heure du serveur comme son **dernier contact**, au plus une fois par
minute (§2.7). Un cache ou une base qui refuse l'écriture ne coûte rien à
l'appel : la vente passe, et les journaux du serveur le disent.

**Chaque appareil a un budget de 600 requêtes par minute**, dépensé par tous les
endpoints Open POS à la fois (y compris la liste des événements). Au-delà, un
`429` avec `Retry-After` (en secondes) et `"code": "rate_limited"` : « pas
maintenant », jamais « non » — une vente en file ainsi refusée reste dans la file
et repart plus tard, sous la même clé. Le budget est large exprès : une caisse
qui vide cent ventes en file tout en relevant son lecteur toutes les deux
secondes en fait environ cent trente dans la pire minute de sa soirée. Seuls les
appareils sont comptés, pas un jeton d'équipe ni une session du back-office. Le
compte est tenu dans le cache de pretix : sans Redis ni memcached, rien n'est
compté et rien n'est refusé.

Les quatre endpoints `terminal/` n'existent que pour une caisse à qui un lecteur
est attribué ; les autres reçoivent `no_terminal`. De même, les écritures
`drawer/` n'existent que pour un appareil rattaché à une caisse espèces ; les
autres reçoivent `no_drawer`, et `GET drawer/` leur répond `"drawer": null`.
Chaque écriture `drawer/` porte une `idempotency_key`, comme l'encaissement. En dehors de `/api/v1`, le
plugin expose aussi `POST /openpos/sumup/<org>/<jeton>/`, où SumUp signale qu'un
paiement lecteur s'est terminé — non authentifié par conception de SumUp, donc
rien de ce qu'il dit n'est cru (§5quinquies).

### Corps de `checkout/`

```json
{
  "idempotency_key": "01J8Z…",
  "positions": [ { "item": 12, "variation": null, "count": 2 } ],
  "payment_type": "cash",
  "cash_given": "20.00",
  "cashier": "Alice",
  "expected_total": "17.00"
}
```

`variation` est optionnel (défaut `null`), `count` va de 1 à 999, au maximum 100
lignes, et **500 articles au plus sur toute la vente** (somme des `count`) : au-delà,
`too_many_items`, en direct comme en rejeu, et dès `terminal/start` pour un panier
destiné au lecteur — un panier payé au lecteur n'est plus mesuré à
l'encaissement. `cash_given` n'est accepté que pour un paiement en espèces, et refusé
dès que `expected_total` est négatif : c'est le tiroir qui paie, rien n'a été
tendu.

Une position peut aussi porter, l'une **ou** l'autre, jamais les deux (§5quater) :

| Champ | Ce que ça veut dire |
|---|---|
| `price` + `description` | Montant libre. Refusé sur tout produit autre que celui désigné dans les réglages, refusé sans motif, refusé à zéro ou en dessous. |
| `refund: true` | Retour de consigne. Le prix reste décidé par le serveur, en négatif. Refusé sur tout produit autre que le produit de consigne, et refusé avec une variante. |

`expected_total` est le **net** : commande moins consignes rendues. C'est le
seul chiffre que le client entend, donc le seul contre lequel il y ait un sens à
vérifier.

Une vente rejouée depuis une caisse qui était coupée porte en plus un bloc
`offline`, et c'est **la seule chose qui débloque un prix envoyé par le
client** :

```json
{
  "idempotency_key": "01J8Z…",
  "positions": [ { "item": 12, "variation": null, "count": 2, "price": "8.50" } ],
  "payment_type": "cash",
  "cash_given": "20.00",
  "offline": {
    "recorded_at": "2026-08-16T22:02:21Z",
    "charged_total": "17.00",
    "sent_at": "2026-08-17T09:15:03.120Z"
  }
}
```

Toutes les lignes doivent porter leur prix ou aucune, la somme doit tomber sur
`charged_total` (garde-fou contre une file corrompue en stockage), et
`expected_total` est interdit — il répondrait à une question que la caisse ne
pouvait pas poser. La réponse ajoute alors `off_tariff` : les lignes dont le
tarif serveur diffère de ce qui a été encaissé. Voir §5ter.

`sent_at`, facultatif (ISO 8601 avec décalage), est l'heure de l'horloge de la
caisse au moment où elle envoie cette tentative. S'il s'écarte de plus de 60 s
de l'heure du serveur, l'horloge de la caisse est fausse de δ = `sent_at` −
maintenant, et `recorded_at` est corrigé de −δ **avant** tout contrôle et tout
enregistrement : c'est l'heure corrigée que jugent les bornes (5 min dans le
futur, sept jours dans le passé), et celle que portent le journal, le paiement et
les pointages. La correction laisse une entrée dans l'historique de la commande
(`pretix_openpos.order.clock_corrected` : « Encaissée hors ligne sur Caisse bar,
dont l'horloge avançait de 6 min 5 s. Datée du …, et non du … comme le disait la
caisse. ») et la réponse porte `clock_correction_seconds`, le nombre de secondes
ajoutées à `recorded_at` — négatif quand l'horloge de la caisse avance, `0` sans
correction. Sans `sent_at` (app plus ancienne), rien ne change.

### Réponse

```json
{
  "order": { "code": "ABCDE", "total": "17.00" },
  "journal_seq": 42,
  "payment_type": "cash",
  "cash_given": "20.00",
  "cash_change": "3.00",
  "datetime": "2026-08-09T21:14:05+02:00",
  "replayed": false,
  "checked_in": 2,
  "checkin_errors": [],
  "off_tariff": [],
  "off_role": [],
  "clock_correction_seconds": 0,
  "deposit_refund": null,
  "deposit_refund_seq": null,
  "net_total": "17.00"
}
```

Sur une transaction qui rend une consigne, `deposit_refund` porte le montant
rendu (positif) et `deposit_refund_seq` le numéro de l'écriture de journal qui
le constate ; `net_total` est ce qui a changé de mains, négatif quand c'est le
tiroir qui paie. Quand rien n'a été vendu, `order.code` est vide et
`order.total` vaut `"0.00"` : il n'y a pas de commande, et en annoncer une à
moins trois euros serait pire que de n'en annoncer aucune.

La réponse ne porte plus de lien vers la commande (`order.url`, jusqu'à la
0.24.2) : construit sur le secret de la commande, il ouvrait au porteur la page
du client, billets et facture compris, et la caisse ne s'en servait pas.

`off_role` est vide sur tout ce que l'app pouvait taper dans la grille qu'on
lui a servie. Quand il ne l'est pas, une caisse a rejoué une vente prise hors de
ce que son rôle couvre : voir §2.7bis.

`replayed` vaut `true` — avec un `200` au lieu d'un `201` — quand la clé
d'idempotence désigne une vente déjà enregistrée, quel que soit le reste du
corps. La réponse est alors celle de la vente d'origine, et ce qui manquait de la
traîne (facture, pointages) est terminé au passage ; `checked_in` y compte ce que
ce rejeu a pointé lui-même, `0` quand rien ne manquait.

### Réponse de `summary/`

```json
{
  "scope": { "event": "Festival", "series": false, "subevent": null },
  "computed_at": "2026-08-17T01:34:05+02:00",
  "event": {
    "count": 486, "cancellations": 3, "cancelled_total": "-14.50",
    "deposit_refunds": 41, "cash": "1391.50", "card": "911.50", "total": "2303.00"
  },
  "device": { "count": 212, "cancellations": 1, "cancelled_total": "-4.00", … },
  "testmode": null,
  "categories": [
    {
      "id": 2, "name": "Bar", "count": 391, "total": "1318.00",
      "items": [
        { "item": 12, "variation": null, "name": "Bière", "variation_name": null,
          "count": 240, "total": "840.00" }
      ]
    }
  ],
  "deposits": {
    "taken": { "count": 212, "total": "212.00" },
    "returned": { "count": 187, "total": "-187.00" },
    "total": "25.00"
  },
  "unallocated": null,
  "devices": [
    { "name": "Bar 1", "serial": "TILL1", "current": true, "count": 212, … }
  ],
  "nights": [
    { "date": "2026-08-15", "count": 231, … },
    { "date": "2026-08-16", "count": 255, … }
  ],
  "first": "2026-08-15T19:02:11+02:00",
  "last": "2026-08-17T01:31:40+02:00"
}
```

Tout l'événement, ou dans une série la date de `scope.subevent`, annulations et
consignes rendues déduites : c'est ce que le tiroir contient. `count` compte des
ventes, pas des lignes de journal ; `cancellations` compte les ventes annulées
(un panier avec des gobelets rendus en est une), et `cancelled_total` est ce
qu'elles ont rendu, déjà compté dans `cash` et `card`. `device` est la part de
l'appareil qui appelle, `null` pour un autre appelant, et `testmode` ce qui est
passé en mode test, compté nulle part ailleurs.

`categories` suit l'ordre de la boutique, `name` à `null` pour les produits sans
catégorie. Les totaux des catégories, le solde des `deposits` et `unallocated`
(l'argent d'écritures sans lignes, `null` d'habitude) font exactement
`event.total`. `devices` met le back-office (`serial` à `null`) en dernier ;
`nights` découpe par soirée, de 6 h à 6 h. `since` reste envoyé, égal à `first`,
pour une app d'avant la 0.19 pas encore rouverte.

### Réponse de `attendance/`

```json
{
  "list": { "id": 3, "name": "Entrée principale" },
  "computed_at": "2026-08-16T21:14:05+02:00",
  "inside": 128,
  "entered": 141,
  "exited": 13,
  "expected": 220,
  "not_arrived": 79,
  "non_admission_entered": 12,
  "items": [
    { "id": 12, "name": "Plein tarif", "inside": 90, "entered": 100, "expected": 150 }
  ],
  "scans": {
    "device": { "admitted": 64, "refused": 3, "other": 1, "offline": 12 },
    "event": { "admitted": 196, "refused": 7, "other": 4, "offline": 12 },
    "devices": [
      { "id": 7, "name": "Porte 1", "current": true, "admitted": 64, "refused": 3, "other": 1, "offline": 12 }
    ]
  }
}
```

`scans` compte les scans de l'événement sur **toutes** ses listes,
pas seulement celle demandée (voir §5.2). `device` vaut `null` pour un appelant
qui n'est pas un appareil, et `id` comme `name` valent `null` sur la ligne des
scans faits depuis le back-office. `id` est celui de l'appareil dans pretix.

Dans une série, tous les chiffres suivent la date de la liste, ou celle de ce
soir sur une liste ouverte à toutes les dates (§5.1).

`inside + exited == entered` et `entered + not_arrived == expected`, toujours :
les quatre chiffres sont tirés de la même population. `list` est facultatif dans
la requête et retombe alors sur la liste configurée pour la caisse ; une liste
inconnue est un 400, pas un repli silencieux sur une autre porte.

### Corps et réponse de `status/`

Envoyé par l'app, au niveau de l'organisateur et sans événement : une file
d'attente appartient à la tablette, pas à une soirée.

```json
{
  "pending_sales": 3,
  "oldest_pending_at": "2026-08-16T19:14:05.000Z",
  "last_sync_at": "2026-08-16T19:02:40.000Z",
  "version": "0.26.0"
}
```

| Champ | Ce qu'il dit |
|---|---|
| `pending_sales` | Obligatoire. Entier de 0 à 2 147 483 647 : les ventes que l'app garde sans avoir pu les envoyer |
| `oldest_pending_at` | Date ISO 8601, ou `null` ; facultatif. Quand la plus ancienne a été encaissée, à l'horloge de la tablette. Ignoré, et gardé à `null`, quand `pending_sales` vaut 0 |
| `last_sync_at` | Date ISO 8601, ou `null` ; facultatif. Quand la file est passée en entier pour la dernière fois |
| `version` | Obligatoire, 64 caractères au plus, vide accepté : le build que l'app fait tourner |

```json
{ "server_time": "2026-08-16T19:14:06.120Z" }
```

`200`, et l'heure du serveur en UTC, au format de `toISOString()` en
JavaScript : l'app peut y lire l'écart de son horloge. Chaque rapport remplace
le précédent, et prend pour heure la réception, pas l'horloge de la tablette ;
il ne touche ni au rôle, ni au lecteur, ni au tiroir de l'appareil. Un rapport
qui ne se lit pas est un `400` par champ, et rien n'en est gardé. Seul un
appareil appairé sous le profil Open POS peut l'envoyer, et à son organisateur :
une session du back-office, un jeton d'API d'équipe ou un appareil sous le
profil pretixSCAN reçoivent `403`.

### Corps et réponse de `cancel/`

```json
{ "seq": 42, "idempotency_key": "01J8Z…", "cashier": "Alice", "reason": "erreur d'article" }
```

```json
{
  "cancellation": { "seq": 43, "kind": "cancellation", "total": "-52.50", "cancels_seq": 42, … },
  "sale":         { "seq": 42, "kind": "sale", "total": "52.50", "cancelled": true, … },
  "replayed": false,
  "already_cancelled": false,
  "by_back_office": false,
  "credit_note": "FESTIVAL-00004",
  "refunded": true,
  "card_refund": "none"
}
```

Trois booléens disent comment on est arrivé à cette annulation :

| Cas | Statut | `replayed` | `already_cancelled` | `by_back_office` |
|---|---|---|---|---|
| Annulation faite par cette requête | `201` | `false` | `false` | `false` |
| Même requête rejouée (même clé) | `200` | `true` | `false` | `false` |
| Vente déjà annulée par cette caisse, sous une autre clé | `200` | `true` | `true` | `false` |
| Vente déjà annulée depuis le back-office de pretix | `200` | `true` | `true` | `true` |

`card_refund` prend les valeurs du §5quinquies (*Annuler une vente carte*).
Pour une annulation faite dans le back-office, il est lu sans rien demander à
SumUp : `none` (pas de lecteur, ou personne n'a demandé de remboursement),
`already`, `pending` ou `failed`. `sale` vaut `null` si la vente annulée ne
peut plus être lue. `credit_note` vaut `null` quand la commande n'avait pas de
facture — voir §5bis.
`sale.positions` sert à remettre les articles au panier ; les prix, eux, sont
repris du catalogue du jour et non du journal, sinon une correction ressusciterait
le tarif d'hier.

### Erreurs utiles

| Statut | Cas | Ce que fait l'app |
|---|---|---|
| 400 `price_changed` | Les prix ont bougé sous le panier | Recharge le catalogue, re-tarife, garde le panneau ouvert |
| 400 `idempotency_key` | Clé absente, malformée, ou finissant par `:refund` | Ne devrait pas arriver : l'app frappe des UUID |
| 503 `sale_in_progress` | Une autre tentative de la même vente est encore en cours d'écriture | Renvoie plus tard sous la même clé (tout 5xx) ; le renvoi est un rejeu |
| 429 `rate_limited` | L'appareil a dépassé son budget de requêtes (600 par minute), sur n'importe quel endpoint Open POS | « Pas maintenant » : attend `Retry-After` et renvoie sous la même clé ; une vente en file y reste |
| 400 `too_many_items` | Plus de 500 articles sur une vente (somme des `count`), en direct, en rejeu ou sur `terminal/start` | Affiche le message ; en rejeu, la vente passe dans la liste des refus |
| 400 `positions` | Variante inconnue ou manquante, montant libre à zéro, consigne sur le mauvais produit | Affiche le message tel quel |
| 400 `item_not_sold` | Produit hors de ce qu'une grille de caisse peut montrer (en direct : hors catalogue du moment ; en rejeu : hors canal Open POS, masqué sans bon, vendu seulement en lot…) | Affiche le message ; en rejeu, la vente passe dans la liste des refus |
| 400 `negative_price` | Rejeu d'une ligne sous zéro qui n'est pas une consigne rendue | Idem |
| 400 `free_amount_elsewhere` | Montant libre (motif) sur un autre produit que celui désigné | Idem |
| 400 `cash_given` | Reçu inférieur au dû, ou montant reçu sur un panier qui paie | Affiche le message |
| 400 `terminal_required` | Vente carte qu'aucun paiement lecteur ne justifie | Ne devrait pas arriver : l'app passe par le lecteur (§5quinquies). Affiche le refus |
| 400 `no_terminal` | Appel `terminal/` depuis une caisse sans lecteur | Idem ; l'app n'offre ce chemin qu'en mode `terminal` |
| 400 `nothing_to_charge` | Panier qui ne doit rien, ou qui rend de l'argent | L'app le dit avant d'appeler : *à régler en espèces* |
| 400 `sold_out` | Produit épuisé, vérifié avant de demander la carte | Affiche le message tel quel |
| 400 `terminal_unreachable` | SumUp a refusé de solliciter le lecteur : lecteur hors ligne, encore occupé par la demande précédente, clé refusée… | Affiche le motif, avec *Réessayer* (nouvelle clé) |
| 400 `no_payment` | `terminal/status` ou `terminal/cancel` sur un panier jamais démarré | Affiche le motif |
| 400 `reader_moved_on` | `terminal/cancel` d'un paiement qui n'est plus celui du lecteur (un paiement plus récent y a été posé, ou la réservation de cinq minutes est passée) et que SumUp dit encore ouvert, ou n'a pas pu dire : rien n'a été envoyé au lecteur. Le corps porte aussi `status`, `amount`, `currency`, `failure`, `sumup_unreachable` | Ne pas croire le paiement annulé ; avec `sumup_unreachable`, redemander plus tard |
| 400 `drawer_closed` | Espèces (vente, consigne rendue, annulation) alors que la caisse espèces de l'appareil n'est pas ouverte | Relit l'état de la caisse ; le panneau de paiement propose de l'ouvrir |
| 400 `drawer_stale` | Espèces alors que la caisse espèces est ouverte depuis un jour précédent | Idem ; le panneau de la caisse propose de la fermer sans compter |
| 400 `drawer_open` | Ouverture d'une caisse déjà ouverte, par exemple depuis l'autre tablette | Revient à la vue de la caisse, relue |
| 400 `count_stale` | Fermeture sur un comptage qu'une vente ou un mouvement a rendu périmé | Revient à la vue de la caisse et demande de recompter |
| 400 `count_required` | Fermeture sans comptage d'une caisse ouverte ce soir | Idem |
| 400 `no_drawer` | Écriture `drawer/` depuis un appareil sans caisse espèces | Relit l'état : le bouton de la caisse disparaît |
| 400 `reason_required` | Entrée ou sortie d'argent sans motif | Affiche le message |
| 400 `idempotency_key` | `cancel/` avec une clé qui désigne l'écriture de quelqu'un d'autre : une vente, l'annulation d'une autre caisse ou du back-office | Ne devrait pas arriver : une clé neuve par annulation |
| 403 sur `checkinrpc/search/` | Terme de recherche de moins de trois caractères hors espaces : « Request denied by device security profile. » | Ne devrait pas arriver : la recherche attend le troisième caractère |
| 401 / 403 | Device révoqué, ou plugin désactivé sur l'événement | Affiche le motif, avec *Réessayer* et *Dépairer* ; l'appairage n'est jamais effacé tout seul |

---

## 9. Développement

Tout tourne dans Docker, il n'y a pas besoin d'un pretix local.

```bash
docker compose up --build
docker compose exec pretix python -m pretix shell < dev/seed.py
```

Le seed est idempotent et affiche un code d'appairage. Back-office sur
http://localhost:8000/control/ avec `admin@localhost` / `admin`.

Le front se compile dans le répertoire statique du plugin :

```bash
cd frontend
npm install
npm run build
npm run dev
```

`npm run dev` lance Vite sur le port 5174 en proxifiant `/api` vers le 8000.
Le build produit des noms de fichiers **stables** (`app.js`, `app.css`) et non
hachés : le cache-busting est le travail de pretix via
`ManifestStaticFilesStorage`, ce qui évite de régénérer le gabarit Django à
chaque build.

### Les tests

Deux suites tournent à chaque push (CI), une troisième série se lance à la main.

**La suite backend** (`tests/`) parle au plugin **en HTTP, à travers un vrai
pretix** : vrai ORM, vraie création de commande, vrai service de check-in, vraie
authentification par device. Elle tourne sur SQLite avec les réglages de test de
pretix et ses migrations désactivées — le schéma est construit depuis les
modèles, ce qui la rend rapide (une dizaine de secondes).

```bash
pip install "pretix==2026.10.*" && pip install --no-deps -e . && pip install pytest pytest-django
pytest

# ou, sans rien installer sur la machine :
docker compose exec pretix sh -c "pip install -q pytest pytest-django && cd /plugin && pytest"
```

Ce qu'elle couvre, fichier par fichier :

| Fichier | Ce qu'il pin |
|---|---|
| `test_checkout.py` | Le serveur seul décide du prix, l'idempotence, le total annoncé, le rendu de monnaie, le check-in immédiat limité aux produits d'admission |
| `test_offline_replay.py` | Ce qu'un rejeu enregistre, et surtout ce qu'il **refuse de refuser** — quota épuisé, produit retiré du canal, déclinaison désactivée |
| `test_cancel.py` | Avoir, remboursement, contre-passation, le rejeu d'une annulation qui avait expiré, une vente déjà annulée retrouvée plutôt que refusée (depuis la caisse ou le back-office, carte comprise), et une clé qui n'est pas la sienne |
| `test_journal.py` | La chaîne de hachage : falsification détectée, ligne supprimée détectée, ajout seul, versions de charge, ce que le point de reprise voit et ne voit pas |
| `test_summary.py` | La recette de tout l'événement (une date dans une série, une annulation retombant sur la date de sa vente), par produit et par catégorie, les consignes à part, par appareil et par soirée, le mode test à part, une annulation qui se nette |
| `test_catalog.py` | Ce que la caisse a le droit de vendre et ce qu'on lui dit de l'événement |
| `test_attendance.py` | Le compteur de présents, produits d'admission seulement |
| `test_door_scans.py` | Le compteur du scanneur : par appareil et pour tout l'événement (une date dans une série), ce qui est un scan et ce qui n'en est pas, la marque hors ligne de pretix, un refus envoyé après coup, une vente en caisse qui n'est plus marquée hors ligne |
| `test_device_roles.py` | Le rôle d'un appareil, et ce que le serveur refuse à une caisse qui a un lecteur |
| `test_device_status.py` | Le dernier contact (une écriture par minute, jamais au prix de l'appel), le contrat de `status/`, et ce que les pages des appareils et des tiroirs en disent, en français et en anglais ; une ligne écrite sans les colonnes de la 0012, comme le ferait une 0.24 remise en place |
| `test_terminal.py` | Le paiement sur le lecteur de bout en bout : panier épinglé, double appui, webhook forgé, remboursement à l'annulation |
| `test_sumup_client.py` | La forme d'un échec SumUp — « refusé », « pas encore », « on n'a pas pu demander » — et qu'un identifiant qui n'en est pas un n'atteint jamais SumUp |
| `test_sumup_backoffice.py` | Les deux écrans matériels : la clé d'API hors des journaux, la permission des réglages pour les lecteurs, un lecteur forgé dans un formulaire, un lecteur donné à une seule caisse, SumUp en panne |
| `test_backoffice.py` | Les écrans, chacun avec sa permission exacte — dont la page de commande de pretix, qu'une vente espèces a déjà mise en 500 |
| `test_arrivals.py` | La page de l'organisateur : une ligne par soirée (une date de série comprise), l'histogramme et tout ce qu'il ne doit pas compter |
| `test_event_arrivals.py` | La page d'une soirée : les arrivées font les entrés, les refus par motif font les refusés, un billet ressorti puis rentré n'arrive qu'une fois, minuit, plusieurs nuits, la liste de la caisse, une date de série |
| `test_security.py` | Ce qu'un token de caisse atteint, et surtout ce qu'il n'atteint pas — dont la liste des invités, ni par une recherche trop courte ni par la liste embarquée d'avant la 0.30 |
| `test_sumup_reconcile.py` | SumUp et pretix mis d'accord, et la ligne ERROR que chaque échec laisse pour l'alerte |

**La suite frontend** (`frontend/src/*.test.ts`) couvre la logique qui décide où
va l'argent : les règles de reprise de la file, ce que dit la porte quand pretix
ne répond pas, l'arithmétique en centimes, la monnaie à rendre sur une commande corrigée
contre un avoir, la clé d'idempotence d'une annulation, et la conduite du
lecteur de carte — dont la règle qu'un serveur injoignable ne s'affiche jamais
comme un refus.

```bash
cd frontend && npm test
```

**Les scripts de `dev/`** se lancent à la main contre la pile docker compose.
Ils ne font pas doublon : ils couvrent ce qui n'existe que dans un système
entier.

| Script | Ce qu'il couvre |
|---|---|
| [`dev/smoke_test.py`](../dev/smoke_test.py) | Bout en bout de l'API : appairage, état de l'appareil, catalogue, vente espèces, rejeu à l'identique, recherche par nom trop courte refusée, annulation retrouvée plutôt que refusée, recette. Bibliothèque standard uniquement |
| [`dev/backoffice_test.py`](../dev/backoffice_test.py) | Rend les pages du back-office avec un vrai navigateur de session, chaque écran avec sa permission exacte — ceux de l'organisateur compris —, et l'export CSV |
| [`dev/concurrency_test.py`](../dev/concurrency_test.py) | Martèle la caisse depuis plusieurs fils et vérifie que le journal tient. **À lancer sur PostgreSQL** : le savepoint du journal est indulgent sur SQLite et impitoyable sur PostgreSQL, ce que la suite backend ne peut pas voir |
| [`dev/arrivals_test.py`](../dev/arrivals_test.py) | Sème son propre organisateur et vérifie l'histogramme, puis la page d'une soirée, sur des données connues |

`OPENPOS_BASE` permet de viser une autre instance que la pile de dev SQLite.

**Le harness visuel** ([`frontend/harness/`](../frontend/harness/)) monte la
vraie app devant un serveur simulé, pour qu'un écran puisse être *regardé* et
pas seulement affirmé. Une suite jsdom ne verra jamais qu'un clavier dépasse
d'un iPad mini ; c'est pourtant ce qui arrivait. Il se lance avec
`npm run dev`, puis :

```
http://localhost:5174/static/pretix_openpos/pwa/harness.html?browser=1
```

Les paramètres d'URL — rôle, lecteur de carte, hors ligne, file d'attente,
photos, palette — sont listés dans [`harness/README.md`](../frontend/harness/README.md).
Trois scripts Playwright l'accompagnent : `shoot.mjs` prend des captures aux
tailles des appareils réellement en service, `measure.mjs` mesure ce qui
dépasse, et `audit.mjs` parcourt dix écrans dans les deux palettes et échoue
sur un texte sous le seuil AA ou une cible tactile sous 44 px. Playwright
n'est volontairement pas dans `package.json` — il télécharge un navigateur à
l'installation — donc `npm i --no-save playwright` avant de s'en servir.

---

## 10. Dépannage

| Symptôme | Cause probable |
|---|---|
| L'app affiche les instructions d'installation alors qu'elle est installée | Le navigateur signale mal son mode d'affichage. Ouvrir une fois `/openpos/?browser=1` |
| 500 sur le JavaScript de la caisse après déploiement | Image construite autrement que par `deploy/Dockerfile` : bundle absent, ou `pretix rebuild` sauté. L'image publiée par la CI est vérifiée sur ce point |
| L'image refuse de démarrer sur le cluster | Image arm64 sur un nœud amd64 : rebâtir avec `--platform linux/amd64` |
| Aucun produit dans le catalogue | Canal **Open POS** non coché sur les produits, ou produits sans quota disponible |
| Les photos de produits ne s'affichent pas | Le produit n'a pas d'image dans pretix — ou les médias sont servis depuis un autre domaine (S3, CDN) : la coquille annonce `img-src 'self' data:`, et une image d'ailleurs est bloquée. La case reste vide, la vente n'est pas gênée |
| Un produit retiré de la vente reste sur la grille | La caisse ne relit le catalogue qu'au repos : panier vide, ni paiement ni écran de fin en cours (§6.2). *Réglages → Recharger le catalogue* le relit tout de suite. S'il reste après ça, pretix le vend encore sur le canal Open POS : le désactiver (*Active*), ou décocher Open POS sur le produit ou sur la déclinaison |
| Un produit reste « Épuisé » alors qu'aucune limite n'est atteinte | Il n'est rattaché à aucun quota : pretix ne peut pas le vendre, et la caisse le montre comme épuisé plutôt que de le laisser au panier pour être refusé au paiement. Créer un quota (illimité au besoin) et l'y rattacher |
| « Une erreur est survenue » avec un 401 ou 403 au lancement | Device révoqué ou supprimé, plugin désactivé sur l'événement — ou un CDN / pare-feu qui conteste la requête. pretix motive toujours ses refus ; une réponse sans motif (une page, pas du JSON) s'affiche « Accès refusé par le serveur (HTTP 403) — peut-être un pare-feu devant pretix… », et c'est presque toujours le second cas. *Réessayer* d'abord ; *Dépairer* seulement si le device a bien été révoqué |
| L'événement n'apparaît pas au moment de l'appairage ou dans *Réglages → Événement* | Plugin non activé sur l'événement (l'app le nomme alors, sous le champ), ou device sans accès à l'événement (*Appareils → cet appareil*). Que la boutique soit en ligne ne compte pas |
| « Faites entrer » ne s'affiche jamais | Aucune liste de contrôle choisie dans *Open POS → Réglages*, ou aucun produit d'admission dans la vente |
| Un billet refuse de se scanner | Code-barres non-QR : passer par la recherche par nom ou une douchette clavier |
| La recherche par nom répond « Request denied by device security profile » | Moins de trois caractères, espaces non comptés : le serveur refuse une recherche qui rendrait toute la liste (§2.3) |
| La porte affiche « Pas de réponse » en rouge | pretix n'a pas répondu au scan en 8 s : réseau coupé, pretix qui redémarre ou débordé. Rescanner le billet, il repart sous le même `nonce` ; la ligne « Pas de connexion » sous l'image dit si l'app se croit coupée (§5ter) |
| La caméra ne démarre pas | Contexte non sécurisé (HTTP), ou autorisation refusée dans les réglages du navigateur ; si une autre app la tenait, la fermer puis toucher *Réessayer la caméra* |
| La recette ne correspond pas au tiroir | Vérifier la ligne « mode test » sur l'écran *Ventes* : elle est comptée à part. Sur un appareil rattaché à une caisse espèces, c'est le rapport de fermeture qui se rapproche du tiroir, pas la recette : elle ne compte ni le fond ni les entrées et sorties d'argent |
| Le tiroir compté dépasse l'attendu | Une caisse du tiroir garde des ventes en espèces pas encore envoyées : c'est dit en orange à côté de l'attendu et sur *Appareils de caisse*. Remettre la tablette en réseau et la laisser les envoyer, puis relire le rapport (§5septies) |
| La caisse refuse les espèces : « La caisse … n'est pas ouverte » | Ouvrir la caisse espèces (bouton billet de la barre du haut) sur un fond compté. Le client peut attendre : rien n'a été enregistré |
| « Ouverte … et jamais fermée » | La caisse espèces n'a pas été fermée une soirée précédente. *Fermer sans compter* sur la caisse, ou fermer depuis son rapport avec le montant si quelqu'un l'a compté, puis ouvrir celle du soir |
| « La caisse a bougé depuis le comptage » à la fermeture | Une vente ou un mouvement est passé depuis, souvent sur l'autre tablette du même tiroir : recompter, puis fermer |
| Le comptage dépasse l'attendu, et le panneau dit que des ventes en espèces ne sont pas encore arrivées | Des ventes faites hors ligne attendent sur l'appareil : l'attendu du serveur ne les compte pas encore. Les envoyer (badge de la barre du haut, *Envoyer maintenant*), puis recompter |
| Bandeau « L'horloge de cet appareil a … d'avance » (ou « de retard ») | Heure de la tablette réglée à la main. *Réglages › Général › Date et heure › Réglage automatique* ; le bandeau part de lui-même à la réponse suivante du serveur |
| Bandeau rouge « Paiement carte de … passé sur le lecteur après avoir été laissé de côté » | Le client a présenté sa carte après que la vente a été prise en espèces par la sortie d'un lecteur sans réponse (§5quinquies). S'il a payé deux fois, rembourser depuis *Ventes → Paiements carte sans vente*, puis presser *Compris* |
| « Le lecteur tient encore le paiement laissé de côté à … » | Ce paiement est encore sur le lecteur : l'annuler sur le lecteur, ou réessayer une minute plus tard. La caisse demande elle-même à l'en retirer dans les premières minutes, dès que le serveur répond, et le serveur libère le lecteur au bout de cinq |
| Panneau d'envoi : « Le serveur refuse cette caisse » | Appareil révoqué ou supprimé dans pretix. Les ventes en attente restent sur l'appareil : l'appairer de nouveau sur le même événement, elles partiront sans doublon |
| « La mémoire de cet appareil est pleine » | Le stockage du navigateur est plein : la tablette ne peut plus garder de ventes hors ligne. Ne plus encaisser hors ligne, libérer de la place, et envoyer ce qui attend dès que le réseau revient |
| L'app reste sur un vieux build | Caisse ou porte, l'app compare sa version à celle du serveur chaque minute au repos, affiche « Nouvelle version — recharger » entre deux clients (à la porte, sur le scanner) et se met à jour seule après 20 s (porte) ou une minute (caisse) sans activité, jamais sans réseau (§2.6). « La nouvelle version n'a pas pu être téléchargée » : le serveur ou le wifi n'a pas livré la coquille ou ses fichiers, l'app reste sur la version qu'elle a et réessaie. Sinon, fermer et rouvrir l'app force la reprise |
| La liste des appareils affiche une ancienne version | Le device n'a pas été rouvert avec du réseau depuis la mise à jour : il déclare sa version à la première ouverture connectée. C'est aussi le moyen de voir, après un déploiement, quels appareils ont repris le nouveau JavaScript |
| *Lecteurs de carte* n'apparaît pas dans le menu, ou répond 403 | L'écran demande le droit de modifier les réglages de l'organisateur, pas seulement les appareils (§2.5) |
| Une alerte sur « Open POS periodic task failed », ou la page Ventes dit que la dernière comparaison avec SumUp est vieille | Lire la ligne ERROR dans les journaux du serveur : l'étape et la réponse de SumUp y sont (§5quinquies, *Quand ça échoue*). `read_history` à chaque passage, c'est souvent une clé d'API révoquée dans SumUp |

---

## 11. Ce qui n'existe pas

Rappel, parce que c'est la première question qu'on se pose en incident :

pas de **remboursement partiel** depuis la caisse — une vente s'annule en entier puis se
refait corrigée, rembourser deux bières sur trois reste un travail de back-office
—, pas de **remboursement libre sur carte** : rendre une consigne se fait en
espèces, et ce n'est pas un choix mais une contrainte de SumUp (§5quater), pas
de **facture partagée entre associations** — une commande est facturée en
entier par celle qui a reçu son argent (§5octies) —, pas d'**impression** de reçu ni de billet, pas de **questions au contrôle**, pas
de **Tap to Pay** (Stripe ne l'expose que par ses SDK natifs), et **aucune
certification fiscale** — le journal est conçu pour qu'un travail de conformité
reste possible, mais aucune revendication n'est faite sur les législations
française, allemande ou autrichienne sur les caisses enregistreuses.

La suite envisagée est décrite dans la [feuille de route du README](../README.md#roadmap).
