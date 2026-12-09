# LE-REGNE-ASSETS — Dossier de ressources du site « SALLE DES FÊTES LE RÈGNE »

Ce dossier est le **cahier des charges de référence et le dossier de ressources** du site vitrine de la salle des fêtes « LE RÈGNE » (Gbégamey, Cotonou, Bénin). Il doit être lu intégralement par l'outil de développement assisté par IA utilisé pour réaliser le site (Bolt.new actuellement). Les consignes ci-dessous regroupent le périmètre fonctionnel, éditorial, graphique et technique validé. En cas de contradiction avec une suggestion automatique, ce README fait foi.

Il ne contient **aucun code, aucune maquette** : uniquement ce README et huit photographies. Ce document est écrit pour être compris sans avoir accès à la conversation qui l'a produit.

---

## 1. L'établissement

**LE RÈGNE** est une salle de fêtes qui accueille des manifestations privées :

- anniversaires
- baptêmes
- mariages
- communions
- communications et rencontres
- autres célébrations et événements

**Caractéristiques communiquées par le propriétaire du projet :**

- une seule salle
- capacité annoncée : 300 personnes
- salle climatisée
- jeu de lumières
- aménagements possibles en tables rondes ou en longue table rectangulaire

L'affiche d'illustration `images/08-temoignage-tiktok.jpeg` reprend les mêmes éléments (« salle des fêtes climatisée de 300 places, équipée de jeux de lumières »).

**Localisation :** Gbégamey, immeuble situé en face du nouveau rond-point, en quittant la SONEB en direction du Collège Clé de la Réussite, Cotonou, Bénin.

---

## 2. Le futur site

Un **site vitrine commercial**, moderne, élégant et accueillant. Il doit permettre au visiteur de :

- découvrir la salle
- comprendre les possibilités d'aménagement
- visualiser les événements que la salle peut accueillir
- consulter les photographies
- trouver facilement l'établissement
- demander des renseignements ou une disponibilité

**Quatre pages envisagées :**

1. **Accueil**
2. **La salle**
3. **Galerie**
4. **Contact et réservation**

**Direction artistique retenue :** identité moderne, éditoriale, élégante et accueillante.

- Ivoire : `#F6F2EA`
- Blanc chaud : `#FFFDFA`
- Anthracite : `#292723`
- Champagne : `#AA895E`
- Beige doux : `#E9E1D5`

Utiliser une typographie serif élégante pour les titres et une sans-serif nette et lisible pour les textes. Garder une interface contemporaine, chaleureuse et soignée. Éviter les clichés royaux ou les couronnes comme thème graphique, l'or omniprésent, le luxe artificiel et les animations excessives. Le bouton principal de la page d'accueil doit porter le libellé **« Voir notre salle »**.

L'identité graphique du site doit suivre cette direction, même si l'affiche existante utilise d'autres couleurs.

Le site est à réaliser dans Bolt.new à partir du dépôt public GitHub. Le résultat attendu est un véritable site vitrine fonctionnel, prêt à être déployé, et non une simple maquette. Rien dans ce dossier n'autorise à inventer des informations commerciales.


### 2.1 Architecture, navigation et parcours

Le site est un **site vitrine multipage** (et non une page unique simulant plusieurs pages). Il comporte exactement les quatre pages publiques suivantes :

1. **Accueil** — présenter immédiatement l'établissement, sa capacité annoncée, son caractère climatisé et son éclairage, montrer une photographie représentative et orienter vers la découverte de la salle ou la prise de contact.
2. **La salle** — expliquer les caractéristiques connues de l'unique salle et montrer les deux possibilités d'aménagement attestées par les informations communiquées : tables rondes et longue table rectangulaire. Ne pas présenter ces configurations comme deux salles différentes.
3. **Galerie** — présenter les sept photographies de la salle avec une mise en page éditoriale et une ouverture des images en grand format. L'affiche de témoignage n'est pas une huitième photo de galerie.
4. **Contact et réservation** — présenter les deux numéros, l'adresse descriptive, le formulaire de demande de renseignements/réservation et les moyens réellement disponibles pour joindre l'établissement.

La navigation principale doit permettre d'accéder clairement à ces quatre pages. Le libellé **« Galerie »** ouvre la page Galerie ; il ne doit pas remplacer ou masquer l'accès au catalogue/la présentation de la salle. Le parcours doit être cohérent sur ordinateur, tablette et mobile. Le pied de page reprend les accès essentiels, les contacts et la navigation sans ajouter de coordonnées non fournies.

Le CTA principal de la page d'accueil est **« Voir notre salle »** et mène à la page « La salle ». Les appels à l'action de contact doivent être explicites et ne doivent jamais laisser croire qu'une date est disponible ou qu'une réservation est déjà confirmée.

### 2.2 Langues et traduction

Le français est la langue par défaut. Le site doit être intégralement disponible en quatre langues :

- Français : `/fr/`
- Anglais : `/en/`
- Allemand : `/de/`
- Espagnol : `/es/`

Toutes les pages, menus, boutons, formulaires, messages de validation, textes alternatifs utiles, paramètres d'affichage et éléments du pied de page doivent être traduits. Il ne doit pas rester de textes d'interface en français dans les versions anglaise, allemande ou espagnole.

Le sélecteur de langue doit être accessible depuis l'en-tête et le menu mobile. Lorsqu'un visiteur change de langue, conserver autant que possible la page équivalente dans la langue choisie ; si cette page n'existe pas, revenir à l'accueil de la langue sélectionnée. La langue choisie doit persister lors de la navigation et des visites suivantes. Utiliser des traductions naturelles et professionnelles, sans modifier les faits ni ajouter de promesses commerciales.

### 2.3 Thèmes d'affichage

Proposer trois choix indépendants de la langue :

- **Clair**
- **Sombre**
- **Système**

Le mode Système suit automatiquement la préférence de thème du système d'exploitation. Le thème sombre doit disposer de vrais tokens de couleurs adaptés (fonds, surfaces, textes, bordures, liens et boutons) et ne doit pas être une simple inversion automatique qui dégrade les photos ou les contrastes. Les photos originales conservent leurs couleurs naturelles.

Le thème sélectionné doit être mémorisé et restauré lors des visites suivantes. Éviter le flash d'un thème incorrect au chargement. Les trois choix doivent être visibles et compréhensibles dans les préférences d'affichage.

### 2.4 Modes de confort et accessibilité

Proposer trois modes de confort, indépendants du thème :

- **Standard** : présentation normale.
- **Doux** : confort visuel renforcé, notamment par une réduction des contrastes agressifs et des effets animés, sans rendre le texte difficile à lire.
- **Contraste élevé** : renforcement des contrastes entre textes, surfaces, bordures et contrôles pour améliorer la lisibilité.

Le mode choisi doit persister indépendamment du thème et de la langue. Ne pas confondre le mode « Doux » avec le thème sombre.

Prévoir un panneau de préférences clair et utilisable au clavier. Le menu mobile et le panneau de préférences doivent partager le même état de réglages : un changement depuis l'un doit être immédiatement reflété dans l'autre. Les panneaux et menus doivent pouvoir être fermés avec la touche Échap et par une action extérieure lorsque cela est approprié. Les contrôles doivent avoir des libellés accessibles, un focus clavier visible et des états compréhensibles.

Respecter la préférence système de réduction des animations (`prefers-reduced-motion`). Les animations ne doivent jamais être nécessaires pour comprendre le contenu ou utiliser le site.

### 2.5 Direction artistique et composition des pages

La direction artistique doit être cohérente sur les quatre pages : moderne, éditoriale, élégante, accueillante et contemporaine. Ne pas produire un template générique avec quatre pages presque identiques.

- Utiliser les couleurs de la palette définie dans la section 2.
- Employer une serif élégante pour les grands titres et une sans-serif très lisible pour les paragraphes, menus, formulaires et boutons.
- Construire une hiérarchie nette : titres expressifs, paragraphes courts, espaces généreux, grilles maîtrisées et alignements cohérents.
- Alterner avec mesure les fonds ivoire, blanc chaud et anthracite pour rythmer les sections. Le beige doux sert de surface secondaire. Le champagne est un accent ponctuel, jamais une couleur dominante.
- Les fonds doivent rester sobres et soutenir les photographies. Pas de motifs décoratifs répétitifs, de grandes formes géométriques artificielles, de faux effets 3D, de dégradés criards, d'ombres lourdes ou d'accumulation de cartes.
- Pas de couronne comme motif de marque, pas de cliché royal, pas de dorure excessive ni de luxe artificiel. Le logo visible sur l'affiche ne doit pas conduire à transformer toute l'identité du site en thème royal.
- Les boutons, liens, champs et éléments de navigation doivent partager un système cohérent d'états normal, survol, focus, actif et désactivé.

**Composition de l'accueil :** utiliser `02-gala.jpeg` comme photographie principale, avec un cadrage maîtrisé dans un conteneur de largeur contrôlée. Cette image fait 1280 × 898 px : ne pas l'étirer en arrière-plan pleine largeur sur un très grand écran ni dépasser sa qualité native. Préserver son ratio autant que possible ; utiliser `object-fit` et un point focal adaptés plutôt que modifier l'original. Une superposition discrète peut être utilisée uniquement si elle améliore la lisibilité du texte, sans dénaturer les couleurs de la salle. L'accroche doit être immédiatement compréhensible et inciter à découvrir le lieu. Le CTA principal reste « Voir notre salle ».

**Arrière-plans :** composer les sections avec les couleurs de la palette et des variations de surfaces, pas avec des images générées qui feraient croire à une autre salle. Les photographies du dépôt sont les seules représentations visuelles authentiques de l'établissement. Ne pas générer de fausses vues intérieures, de façades, d'invités ou de décorations inexistantes.

**Galerie :** utiliser une grille éditoriale responsive, avec des formats et proportions variés mais équilibrés, des recadrages uniquement à l'affichage, des légendes factuelles si nécessaires et une ouverture en grand format. Ne pas forcer toutes les images dans le même recadrage si cela coupe les éléments importants.

**Mouvements :** transitions douces et animations progressives discrètes (apparition légère au défilement, interactions subtiles). Pas de mouvement permanent, de parallaxe agressive, de zoom excessif ou d'animation de jeu vidéo. Le site doit rester fluide et lisible avec les animations désactivées.

### 2.6 Formulaire, contacts et limites de réservation

Afficher les deux numéros communiqués par l'établissement :
- `+229 01 97 88 19 23`
- `+229 01 60 64 54 54`

Créer des liens téléphoniques fonctionnels (`tel:`) pour les deux numéros. Ne pas supposer que les deux numéros sont actifs sur WhatsApp : ne créer un bouton WhatsApp que pour un numéro dont l'usage WhatsApp est effectivement confirmé. Ne pas inventer d'adresse e-mail.

Le formulaire de contact/réservation peut recueillir les informations utiles à une demande (nom, moyen de rappel, type d'événement, date souhaitée, nombre approximatif de personnes et message libre). Les champs doivent être traduits dans les quatre langues et les champs obligatoires doivent être clairement indiqués. Le formulaire doit expliquer qu'il s'agit d'une **demande de renseignements ou de disponibilité**, pas d'une réservation confirmée.

Sans service d'envoi ou backend réellement configuré, le formulaire ne doit pas prétendre transmettre automatiquement la demande. Il peut préparer un message que le visiteur pourra copier ou utiliser pour contacter l'établissement par téléphone. Ne pas stocker des données personnelles dans un service externe non prévu.

Aucun calendrier de disponibilité, prix, devis automatique, paiement, compte client, CRM, espace administrateur ou confirmation automatique ne fait partie de cette phase vitrine.

### 2.7 Localisation et itinéraire

Afficher l'adresse descriptive communiquée : « À Gbégamey, dans l'immeuble situé en face du nouveau rond-point, en quittant la SONEB en direction du Collège Clé de la Réussite, Cotonou, Bénin. »

Aucune coordonnée GPS ni épingle Google Maps vérifiée n'est fournie dans le dossier. Ne pas inventer de latitude/longitude, de repère cartographique précis ou de fiche Google Business. Ne pas afficher une carte pointant vers un lieu supposé. Le bouton « Obtenir l'itinéraire » ne doit être activé que lorsqu'une destination réelle et vérifiée est disponible. En attendant, afficher clairement l'adresse descriptive sans faux itinéraire.

### 2.8 TikTok et liens externes

Compte TikTok communiqué pour l'établissement : https://www.tiktok.com/@salledefeteleregne?_r=1&_t=ZS-9C4x1ns6COs

Ce lien peut être présenté comme un accès au compte TikTok de l'établissement. Ne pas inventer d'autres réseaux sociaux, de statistiques, de publications ou de contenus. Ouvrir les liens externes de façon accessible et explicite.

### 2.9 Référencement, qualité technique et livraison

Le site doit être préparé pour un déploiement public et un référencement naturel correct :

- HTML sémantique, titres hiérarchisés et un seul H1 principal par page.
- Titres SEO et méta-descriptions uniques et traduits pour chaque page et chaque langue.
- Balises de langue correctes (`lang`) et URLs localisées cohérentes.
- Balises Open Graph et aperçu de partage propres au site.
- `sitemap.xml` et `robots.txt` cohérents avec les routes réellement disponibles.
- Liens internes fonctionnels, page introuvable adaptée et navigation sans liens morts.
- Images avec textes alternatifs factuels, dimensions déclarées et chargement différé pour les images hors écran. L'image principale doit être priorisée sans être agrandie au-delà de sa résolution.
- Optimisation raisonnable du poids des images et des ressources, sans détériorer les originaux du dépôt.
- Responsive réel sur mobile, tablette et ordinateur ; aucun débordement horizontal.
- Accessibilité clavier, focus visible, contrastes suffisants, labels de formulaire, structure sémantique et réduction des animations.
- Code organisé, composants réutilisables, pas de dépendances superflues, pas de secrets ni de clés API exposés.
- Vérifier les quatre routes linguistiques, les quatre pages, les sélecteurs de langue, les thèmes, les modes de confort, les menus, les liens téléphoniques, le formulaire et la galerie.
- Corriger les erreurs de compilation et de console avant de considérer le travail terminé.

**Critère de livraison :** un site vitrine complet, cohérent visuellement et fonctionnel, avec les quatre pages et les quatre langues, qui peut être prévisualisé et déployé. Ne pas s'arrêter à une maquette, à une page d'accueil seule ou à un plan de réalisation. Si une fonctionnalité dépend d'une donnée absente, la laisser proprement inactive et expliquer la limite dans le rapport de livraison plutôt que d'inventer la donnée.

---

## 3. Arborescence

```
LE-REGNE-ASSETS/
├── README.md
└── images/
    ├── 01-anniversaire.jpeg
    ├── 02-gala.jpeg
    ├── 03-fleurs-blanches-rouges.jpeg
    ├── 04-fleurs-blanches-roses.jpeg
    ├── 05-tables-rondes.jpeg
    ├── 06-longue-table-detail.jpeg
    ├── 07-longue-table.jpeg
    └── 08-temoignage-tiktok.jpeg
```

Les fichiers sont les photos originales reçues, **sans recadrage ni retouche**. Seuls les noms ont changé (correspondance en section 8). Extension d'origine conservée : `.jpeg`.

---

## 4. Inventaire des images

Les descriptions ci-dessous décrivent **ce qui est réellement visible** sur chaque image, vérifié photo par photo. Les dimensions sont en pixels (largeur × hauteur).

### `images/01-anniversaire.jpeg` — 1280 × 954

**Contenu visible :** vue large de la salle aménagée pour un anniversaire. Fond de scène avec ballons noirs et dorés, panneaux dorés scintillants, néon « Happy Birthday » et table dorée devant. Tables rondes aux nappes blanches, chaises habillées de housses blanches avec nœud doré. Plafond avec guirlandes lumineuses courbes bleues et vertes, spots, lustres, éclairage violet sur les murs, colonnes blanches. Sol carrelé gris clair. Aucun invité n'est visible.
**Rôle prévu :** illustrer les anniversaires et l'ambiance festive ; pertinente aussi pour montrer le jeu de lumières.
**Texte alternatif suggéré :** « Salle Le Règne décorée pour un anniversaire, avec ballons noirs et dorés, tables rondes et éclairage lumineux au plafond ».

### `images/02-gala.jpeg` — 1280 × 898

**Contenu visible :** vue frontale de la salle dressée : tables rondes avec nappes blanches, serviettes terracotta, sous-assiettes dorées tressées, centres de table floraux et un chandelier décoratif en cristal et doré. Chaises blanches. Plafond avec guirlandes lumineuses vertes et lustres. À droite, une scène ou un espace d'animation avec micros et instruments. Aucun invité n'est visible.
**Rôle prévu :** photographie principale potentielle de la page d'accueil et de la page « La salle ».
**Texte alternatif suggéré :** « Vue générale de la salle Le Règne avec ses tables rondes dressées et son plafond lumineux ».

### `images/03-fleurs-blanches-rouges.jpeg` — 1026 × 1280

**Contenu visible :** gros plan, faible profondeur de champ, sur un bouquet de fleurs blanches et orange-rouge dans un vase, verres à pied, assiette carrée avec serviette terracotta, sous-assiette dorée tressée, nappe blanche à motif de roses. Éclairage violet en arrière-plan.
**Rôle prévu :** détail de décoration de table ; section sur le soin apporté à la décoration.
**Texte alternatif suggéré :** « Détail d'une table dressée avec bouquet de fleurs blanches et rouges ».

### `images/04-fleurs-blanches-roses.jpeg` — 995 × 1280

**Contenu visible :** table dressée avec un centre de table en cristal et métal doré à étages, surmonté d'une composition de fleurs **blanches et orange/ambre** (pas roses malgré le nom du fichier). Verres, assiettes, serviettes terracotta, sous-assiettes dorées, chaises blanches à l'arrière-plan, rideaux bruns, éclairage bleu et violet.
**Rôle prévu :** compléter la présentation des détails de décoration.
**Texte alternatif suggéré :** « Centre de table en cristal doré avec compositions florales sur une table de réception ».

### `images/05-tables-rondes.jpeg` — 934 × 1280

**Contenu visible :** une table ronde à nappe blanche, vase en verre avec fleurs blanches et rouges, verres, assiettes carrées avec serviettes terracotta, sous-assiettes dorées tressées. À l'arrière-plan : d'autres tables, chaises blanches, colonnes, un climatiseur de type armoire, un rideau blanc, éclairage vert au plafond.
**Rôle prévu :** illustrer l'aménagement en tables rondes.
**Texte alternatif suggéré :** « Table ronde dressée dans la salle Le Règne, avec d'autres tables en arrière-plan ».

### `images/06-longue-table-detail.jpeg` — 965 × 1280

**Contenu visible :** vue rapprochée d'une longue table prise à travers le dossier d'une chaise blanche : chemin de table orange à paillettes, assiettes carrées blanches, serviettes terracotta, couverts dorés. Salle floue à l'arrière-plan avec éclairage violet.
**Rôle prévu :** complément de l'aménagement en longue table ; ambiance de détail.
**Texte alternatif suggéré :** « Détail d'une longue table dressée avec chemin de table orange et couverts dorés ».

### `images/07-longue-table.jpeg` — 1280 × 974

**Contenu visible :** une longue table rectangulaire à nappe blanche, chemin de table orange à paillettes, assiettes carrées blanches avec serviettes terracotta pliées, chaises blanches de chaque côté, posée sur un tapis d'herbe synthétique verte. Tables rondes dressées en arrière-plan.
**Rôle prévu :** illustrer l'aménagement en longue table rectangulaire.
**Texte alternatif suggéré :** « Longue table rectangulaire dressée avec chemin de table orange, dans la salle Le Règne ».

### `images/08-temoignage-tiktok.jpeg` — 1068 × 1280

**Contenu visible :** une **affiche graphique** (fond rose magenta, éléments dorés) intitulée « TÉMOIGNAGE CLIENT » avec le sous-titre « Découvrez ce que nos clients pensent de nous ! ». Au centre, un message de remerciement (voir section 5). En bas : texte de présentation de la salle, deux numéros de téléphone, l'adresse et le logo « SALLE DES FÊTES LE RÈGNE ».
**Rôle prévu :** section indépendante consacrée aux témoignages et à l'expérience autour du lieu.
**Précautions :** voir section 5.

### Remarques sur la qualité

Les photos viennent de WhatsApp (compression, environ 1000 à 1280 px sur le grand côté). Elles conviennent pour une utilisation en tailles courantes ; les afficher en pleine largeur sur très grand écran peut les rendre floues. Les originaux non compressés, s'ils existent, sont à demander au propriétaire.

---

## 5. Utilisation du visuel de témoignage `08-temoignage-tiktok.jpeg`

- Il s'agit d'une affiche graphique de témoignage, pas d'une capture de l'interface TikTok. Ne pas la présenter comme un avis TikTok.
- Le message est présenté comme un message privé de remerciement. **L'auteur n'est pas identifié.** Ne pas lui attribuer de nom, de prénom, de profession ou de rôle, et ne pas inventer de date, de note ou d'étoiles.
- **Ne pas modifier, résumer, traduire ni compléter** le texte du témoignage. Soit afficher l'image telle quelle, soit reprendre la transcription ci-dessous sans changement.
- Ne pas fabriquer d'autres témoignages à partir de celui-ci. S'il n'y en a qu'un, la section en présente un seul.

**Transcription du message** (à vérifier à l'œil par rapport à l'image) :

> Bonjour ma chérie 🥰 je voulais vraiment te dire merci du fond du cœur. Franchement, tu as assuré ! La salle était juste trop belle, exactement comme on voulait. Dès qu'on est entrés, j'ai eu les larmes aux yeux 😭 Tout le monde nous a complimentés. La déco, la clim, le confort. Même ma belle-mère qui est très exigeante était conquise 😂 Tu nous as facilité la vie du début à la fin. On sent que tu fais les choses avec passion, et ça fait toute la différence. Merci infiniment encore. 🙏🏾

**Informations imprimées sur l'affiche fournie par l'établissement :**

- Texte : « Salle des fêtes climatisée de 300 places, équipée de jeux de lumières »
- Contacts / réservations : (+229) 01 97 88 19 23 / 01 60 64 54 54
- Adresse : Gbégamey, immeuble en face du nouveau rond point, en quittant la SONEB pour le collège Clé de la Réussite
- Logo : couronne dorée au-dessus d'un « R », mention « SALLE DES FÊTES LE RÈGNE »

---

## 6. Informations non communiquées

Ne pas inventer les informations ci-dessous. Si elles ne sont pas nécessaires à la compréhension du site, les omettre entièrement de l'interface publique. Ne jamais afficher de texte de remplissage comme « à compléter », « à confirmer » ou « à vérifier » :

- tarifs, forfaits, acomptes, conditions de réservation ou d'annulation
- horaires d'ouverture, calendrier ou disponibilités
- adresse postale exacte (numéro, rue) et coordonnées GPS
- e-mail, WhatsApp, noms de comptes de réseaux sociaux
- capacité **par configuration** (la capacité de 300 personnes est annoncée pour la salle, sans précision selon tables rondes ou longue table)
- nombre de tables ou de chaises, surface de la salle
- services inclus ou non : décoration, traiteur, sonorisation, DJ, animation, personnel, mobilier, vaisselle, parking, groupe électrogène, vestiaires, sécurité
- noms de clients, d'événements ou de partenaires

**Les photographies ne prouvent pas à elles seules l'existence d'équipements ou de prestations.** Exemples : des instruments et du matériel de scène apparaissent sur la photo 02, des climatiseurs sont visibles sur certaines photos, la décoration est visible sur plusieurs photos. Cela montre ce qui était présent le jour de la prise de vue, pas ce qui est proposé, inclus ou disponible pour un autre client. La décoration, par exemple, peut avoir été apportée par un prestataire pour l'événement photographié.

De même, les photos ne montrent aucun invité : ne pas écrire de texte laissant entendre que ces photos représentent des événements précis, des clients réels ou un nombre de participants.

---

## 7. Instructions d'utilisation pour Bolt.new (ou tout outil de développement IA)

1. **Utiliser les images à leur chemin exact** (section 3), sans les renommer ni les déplacer sans nécessité. Si elles doivent être copiées ailleurs pour la construction du site, conserver les noms de fichiers.
2. **Ne pas modifier les originaux.** Pour adapter un cadrage, passer par le style d'affichage (recadrage à l'affichage) plutôt que d'écraser le fichier.
3. **Textes alternatifs :** utiliser ceux de la section 4, ou des variantes tout aussi factuelles.
4. **Suggestion d'usage par page** :
   - *Accueil* : `02-gala.jpeg` comme grande image principale ; `01-anniversaire.jpeg` pour illustrer l'ambiance festive. Le bouton principal est « Voir notre salle ».
   - *La salle* : `02-gala.jpeg`, `05-tables-rondes.jpeg`, `07-longue-table.jpeg` et `06-longue-table-detail.jpeg` pour montrer les configurations ; `03` et `04` pour les détails de table.
   - *Galerie* : présenter les sept photos de la salle. Garder l'affiche 08 dans une section témoignage indépendante.
   - *Contact et réservation* : présenter l'adresse descriptive de la section 1 et intégrer une carte ou un lien d'itinéraire Google Maps uniquement à partir d'un repère géographique réel et vérifié. Ne pas fabriquer de coordonnées ni de lien cartographique.
5. Les numéros imprimés sur l'affiche 08 sont des coordonnées communiquées par l'établissement : `+229 01 97 88 19 23` et `+229 01 60 64 54 54`. Les utiliser pour les coordonnées et le contact/réservation du site. Ne pas inventer de troisième numéro.
6. Le site comporte une seule salle, d'une capacité annoncée de 300 personnes. Ne jamais créer de pages ou de cartes présentant plusieurs salles.
7. La réservation en ligne ne doit pas simuler une disponibilité ni annoncer une réservation confirmée. Un formulaire peut préparer un message destiné au contact indiqué, mais ne doit pas prétendre l'envoyer automatiquement si aucun mécanisme d'envoi n'est réellement configuré.
8. Ne jamais afficher de mentions telles que « à confirmer », « à compléter » ou « à vérifier ». Si une donnée non communiquée est indispensable à une fonctionnalité, ne pas activer cette fonctionnalité tant que la donnée n'est pas disponible ; conserver une présentation publique cohérente et finalisée.

---

## 8. Traçabilité : fichiers d'origine → noms actuels

Les huit fichiers reçus portaient des noms WhatsApp du type `WhatsApp Image 2026-12-09 at 13.05.12.jpeg`.

| Nom actuel | Fichier d'origine |
|---|---|
| `01-anniversaire.jpeg` | `WhatsApp Image 2026-12-09 at 13.05.13.jpeg` |
| `02-gala.jpeg` | `WhatsApp Image 2026-12-09 at 13.05.12 (3).jpeg` |
| `03-fleurs-blanches-rouges.jpeg` | `WhatsApp Image 2026-12-09 at 13.05.12 (1).jpeg` |
| `04-fleurs-blanches-roses.jpeg` | `WhatsApp Image 2026-12-09 at 13.05.12 (2).jpeg` |
| `05-tables-rondes.jpeg` | `WhatsApp Image 2026-12-09 at 13.05.13 (2).jpeg` |
| `06-longue-table-detail.jpeg` | `WhatsApp Image 2026-12-09 at 13.05.13 (1).jpeg` |
| `07-longue-table.jpeg` | `WhatsApp Image 2026-12-09 at 13.05.12.jpeg` |
| `08-temoignage-tiktok.jpeg` | `WhatsApp Image 2026-12-09 at 13.05.13 (3).jpeg` |

### Écarts entre le brief initial et les photos réelles

Les images n'ont pas pu être associées une à une aux descriptions du brief. Ce dossier suit **les photos**, pas le brief :

- Les chaises sont **blanches** (type chiavari) ou habillées de housses blanches ; elles ne sont pas dorées. Le doré est visible sur les sous-assiettes, les couverts, les centres de table et les nœuds de housses de la photo 01.
- Les serviettes sont **terracotta** et le chemin de table des photos 06 et 07 est **orange à paillettes**, pas doré.
- Aucune photo ne montre d'invités.
- Les fleurs de `04` sont blanches et ambre, pas roses.
- Le brief prévoyait deux vues de tables rondes (« tables rondes » et « tables rondes perspective ») et une seule de longue table. Les photos contiennent **deux longues tables (06 et 07)** et une seule vue consacrée à une table ronde (05) ; les photos 02, 03 et 04 montrent aussi des tables rondes, mais en vue large ou en détail de décor. Le fichier `06` porte donc le nom `longue-table-detail` et non `tables-rondes-perspective`, pour ne pas induire Lovable en erreur.
