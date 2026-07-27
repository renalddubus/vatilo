# Architecture logicielle

Statut : proposition initiale

Produit : **Vatilo — Assistant de conduite**

Portée : MVP iOS 17+ et Android 8+

Principe : local, hors ligne pendant la conduite, silencieux par défaut

## 1. Résumé exécutif

Le système est composé de deux applications mobiles natives qui implémentent le
même contrat métier. Chaque application reçoit les positions du système,
interroge une base géospatiale locale, détermine le segment routier probable,
évalue des règles explicites puis, seulement si toutes les conditions sont
réunies, demande une alerte audio.

```mermaid
flowchart LR
    OS["Localisation du système"] --> L["Location Service"]
    L --> Q["Validation de l'échantillon"]
    Q --> M["Recherche et appariement au segment"]
    DB[("Snapshot SQLite local")] --> M
    M --> E["Moteur d'éligibilité"]
    E --> S["Machine d'état d'alerte"]
    S --> A["Audio / vibration"]
    E --> O["Observations locales agrégées"]
    O --> C["Coach facultatif"]
```

L'interface, l'audio, SQLite et les API de localisation sont des adaptateurs.
Le cœur métier ignore SwiftUI, Compose, Core Location, Google Play services et
le format physique de la base.

## 2. Périmètre et non-objectifs du MVP

### Inclus

- démarrage et arrêt explicites d'une session ;
- suivi au premier plan, écran verrouillé et arrière-plan autorisé par l'OS ;
- affichage de la vitesse, de la limitation connue et de la qualité GPS ;
- détection locale des zones, du sens et du segment ;
- pré-alerte et alerte principale avec anti-répétition ;
- base embarquée et remplacement atomique par un snapshot plus récent ;
- rejeu déterministe de trajets GPX ;
- suppression des données locales depuis les réglages.

### Exclus

- navigation et calcul d'itinéraire ;
- cartographie temps réel ;
- compte, synchronisation, publicité et télémétrie distante ;
- collecte communautaire ;
- CarPlay et Android Auto ;
- conduite entièrement automatique en arrière-plan sans action de l'utilisateur ;
- IA générative ou modèle appris dans le chemin critique ;
- coach personnalisé dans la première version publique.

## 3. Risques à lever avant le développement complet

### 3.1 Données routières

La localisation fournit latitude, longitude, vitesse, cap, horodatage et
précision ; elle ne fournit pas de manière fiable « la route courante » ni sa
limitation. Une base de simples points de zones ne suffit pas pour distinguer
deux voies parallèles, un échangeur ou une route qui passe sous une autre.

Le snapshot doit donc contenir, au minimum, la géométrie du segment concerné,
son sens de circulation et sa limitation. Le jalon initial doit valider :

- la licence et le droit de redistribution de la source ;
- la couverture et la fréquence de mise à jour ;
- la précision géométrique et les conventions de sens ;
- la capacité à corriger et retirer une zone ;
- le vocabulaire produit et la conformité juridique dans chaque pays ciblé.

Sans source fiable, le projet ne doit pas passer au développement produit.

### 3.2 Exécution en arrière-plan

Les deux plateformes imposent des permissions, indicateurs et limites propres.
Sur Android, une session visible utilise un service de premier plan déclaré pour
la localisation et une notification persistante. Sur iOS, la session active
utilise Core Location avec le mode de localisation en arrière-plan et les
autorisations appropriées. Dans les deux cas, l'utilisateur doit comprendre
quand le suivi est actif et pouvoir l'arrêter immédiatement.

L'architecture ne promet pas qu'un processus tué par l'utilisateur ou le
système continuera à fonctionner. Les scénarios de reprise font partie des
tests d'acceptation.

### 3.3 Faux positifs

Le risque principal n'est pas de rater une animation mais d'alerter sur la
mauvaise route. En cas d'incertitude sur la position, le segment, le sens ou la
fraîcheur des données, le moteur s'abstient et l'interface indique un état
dégradé sans alerte sonore.

## 4. Organisation du code

| Cible | Socle retenu |
|---|---|
| iOS | Swift 6, SwiftUI, Core Location, AVFoundation, SQLite, iOS 17+ |
| Android | Kotlin, Jetpack Compose, Fused Location Provider, Room/SQLite, service de premier plan, API 26+ |

Les SDK de compilation et de ciblage prennent la dernière version stable validée
au début du jalon, puis sont épinglés dans les fichiers de build et la CI. Une
montée de version est une modification testée, jamais un changement implicite.

La Clean Architecture est appliquée par dépendances, pas par accumulation de
dossiers génériques. Une organisation par fonctionnalité garde ensemble règles,
ports et tests.

```text
vatilo/
├── docs/
├── contracts/
│   ├── zone-snapshot.schema.json
│   ├── engine-scenarios.schema.json
│   └── golden-scenarios/
├── ios/
│   ├── App/
│   ├── Features/DriveSession/
│   ├── Domain/
│   ├── Infrastructure/
│   └── Tests/
├── android/
│   ├── app/
│   ├── feature-drive-session/
│   ├── domain/
│   ├── infrastructure/
│   └── tests/
├── tools/
│   ├── snapshot-builder/
│   └── gpx-replay/
└── testdata/
    ├── gpx/
    └── expected/
```

Les noms exacts pourront suivre les conventions de chaque plateforme. La règle
non négociable est le sens des dépendances :

```mermaid
flowchart BT
    UI["UI et cycle de vie"] --> APP["Cas d'usage"]
    INFRA["GPS, SQLite, audio, fichiers"] --> PORTS["Ports du domaine"]
    APP --> DOMAIN["Entités et règles"]
    PORTS --> DOMAIN
```

Le domaine n'importe aucun framework mobile.

### Identité technique

Le nom affiché par les deux applications est `Vatilo`. Les nouveaux modules,
schémas, artefacts et jeux de données utilisent `vatilo` comme identifiant
technique ; ils ne reprennent pas les anciens noms de travail.

Les identifiants de plateforme suivent les formes
`com.<organisation>.vatilo` pour iOS et Android. Le domaine inversé de
l'organisation doit être confirmé avant la création des cibles de production ;
aucun placeholder n'est admis dans un build distribué.

## 5. Composants

### 5.1 Drive Session

Cas d'usage orchestrateur : `start`, `pause`, `resume`, `stop`. Il possède l'état
visible de la session, branche les flux de localisation au moteur et garantit la
libération des ressources. Il ne contient aucune règle géospatiale.

États : `idle`, `starting`, `tracking`, `degraded`, `stopping`, `failed`.

### 5.2 Location Service

Adaptateur des API officielles. Il normalise chaque mesure dans un contrat
commun :

```text
LocationSample
- coordinate
- monotonicTimestamp
- wallClockTimestamp
- groundSpeedMps
- courseDegrees
- horizontalAccuracyM
- speedAccuracyMps (si disponible)
- sourceAgeMs
```

Il rejette les valeurs manifestement invalides mais ne choisit jamais une zone.
Le temps monotone sert aux durées et délais afin d'éviter les sauts de l'horloge
civile.

### 5.3 Zone Repository

Port de lecture du domaine. Responsabilités :

- trouver les segments candidats dans une enveloppe géographique ;
- charger zone, géométrie, sens, limitation et métadonnées ;
- exposer la version et l'âge du snapshot ;
- ne jamais télécharger ou remplacer la base pendant une lecture de session.

SQLite avec index R-Tree est le choix initial. Les géométries sont stockées dans
un format compact et décodées hors du thread d'interface.

### 5.4 Map Matcher local

Il classe les segments candidats à partir de :

- distance perpendiculaire à la polyligne ;
- cohérence du cap avec le sens du segment ;
- continuité avec le segment retenu précédemment ;
- vitesse et précision de la mesure ;
- connectivité routière disponible dans le snapshot.

Il renvoie un résultat explicite (`matched`, `ambiguous`, `none`) et un niveau de
confiance. Une ambiguïté ne peut pas être transformée en alerte par l'interface.
Le modèle initial est déterministe ; un HMM ou un graphe plus complet ne sera
ajouté que si les scénarios de référence le justifient.

### 5.5 Alert Engine

Fonction pure ou objet sans dépendance plateforme. Entrées : échantillon validé,
segment apparié, zone candidate, configuration interne et état précédent.
Sorties : nouvel état et intentions d'effets.

Une zone n'est éligible que si toutes les conditions suivantes sont vraies :

1. données et mesure suffisamment fraîches et précises ;
2. segment apparié sans ambiguïté ;
3. sens cohérent ;
4. zone située devant le véhicule ;
5. distance ou temps d'arrivée dans la fenêtre d'anticipation ;
6. vitesse mesurée supérieure au seuil filtré ;
7. zone non alertée pendant la période anti-répétition.

La « marge technique » compense l'incertitude et évite l'oscillation. Ce n'est
pas une tolérance légale et elle ne devrait pas être exposée comme un réglage de
dépassement de vitesse. Elle est versionnée avec les règles et couverte par des
tests.

### 5.6 Alert State Machine

```mermaid
stateDiagram-v2
    [*] --> HorsZone
    HorsZone --> Candidate: zone fiable devant
    Candidate --> PreAlerte: seuil pré-alerte franchi
    Candidate --> HorsZone: candidat perdu / conforme
    PreAlerte --> Alerte: seuil principal et survitesse
    PreAlerte --> Termine: zone passée / vitesse conforme
    Alerte --> Termine: effet émis une fois
    Termine --> Cooldown
    Cooldown --> HorsZone: zone suffisamment éloignée
```

Chaque transition porte une raison structurée. L'audio est un effet demandé par
la machine, jamais une décision prise par la vue. Une clé `zone + sens + passage`
évite les répétitions lors des oscillations GPS.

### 5.7 Alert Presenter

Adaptateur AVFoundation côté iOS et API audio officielles côté Android. Il gère
la politique audio (bip ou voix, volume relatif, interruption), mais ne décide
ni du moment ni du contenu sémantique de l'alerte.

### 5.8 Driving Coach

Module facultatif et hors du chemin critique. Il consomme des événements
minimisés (`lateBraking`, `stableSpeed`, `alertReactionDelay`) et produit des
conseils lorsque la session est terminée. Il ne peut pas invoquer l'audio de
sécurité ni modifier directement l'Alert Engine.

La première implémentation devrait être statistique et explicable. Un modèle
local n'est justifié que s'il améliore une métrique définie par rapport à ces
règles simples.

## 6. Modèle de données

Le brief initial est complété pour rendre possibles la recherche spatiale,
l'appariement et les mises à jour atomiques.

```text
snapshot_metadata
- schema_version
- dataset_version
- territory
- generated_at
- source_name
- source_license
- min_app_version
- content_sha256

zones
- id
- type
- speed_limit_kph
- confidence
- valid_from / valid_until (facultatif)
- source_ref
- version

segments
- id
- zone_id
- geometry_blob
- direction_mode
- bearing_start / bearing_end
- length_m
- road_class

segment_bounds (R-Tree)
- segment_id
- min_lat / max_lat
- min_lon / max_lon
```

Les coordonnées ne sont pas enregistrées dans un journal par défaut. Pour le
diagnostic volontaire, un export local temporaire, clairement activé et
révocable, pourra être conçu séparément.

## 7. Installation d'un snapshot

Une mise à jour ne modifie jamais la base active en place.

1. Télécharger vers un fichier temporaire lorsque l'utilisateur l'autorise.
2. Vérifier taille, signature, condensat, version de schéma et territoire.
3. Ouvrir la base en lecture seule et exécuter les contrôles d'intégrité.
4. Refuser une version incompatible ou plus ancienne, sauf procédure explicite.
5. Fermer les lecteurs, renommer atomiquement la base validée puis rouvrir.
6. Conserver au plus une version précédente pour récupération, puis la supprimer.

La clé publique de vérification est embarquée dans l'application. TLS protège le
transport ; la signature protège l'artefact. Le fournisseur d'hébergement ne
reçoit aucune donnée de trajet.

## 8. Stratégie énergétique

Le pilotage GPS est une machine d'état mesurable :

| Mode | Situation | Localisation | Recherche locale |
|---|---|---|---|
| Arrêt | aucune session | désactivée | aucune |
| Croisière | aucun candidat proche | précision/frequence modérées | rayon limité, cadence réduite |
| Approche | zone plausible à l'horizon | précision élevée | à chaque mesure utile |
| Passage | zone imminente | précision élevée | moteur complet |
| Dégradé | GPS ancien/imprécis | adaptation OS | pas d'alerte |

Les seuils exacts sont calibrés sur appareil. On mesure énergie par heure,
température, cadence réelle, temps passé dans chaque mode et impact écran
éteint. Aucun chiffre de batterie n'est promis avant un test terrain reproductible.

## 9. Confidentialité et sécurité

- aucune identité utilisateur ;
- aucune permission réseau nécessaire pour une session de conduite ;
- permissions demandées au moment où leur usage est expliqué ;
- historique du coach désactivable et supprimable ;
- agrégats plutôt que traces, avec rétention courte et documentée ;
- protection des fichiers par les mécanismes natifs de la plateforme ;
- secrets de signature absents des applications et du dépôt ;
- données d'entrée, snapshot et GPX considérés comme non fiables ;
- journaux de production sans coordonnées, adresse ni identifiant persistant ;
- écran permanent indiquant clairement si le suivi est actif.

Une analyse de menaces et une revue juridique précèdent la bêta. « Tout reste sur
le téléphone » doit être vérifié aussi pour les SDK, les sauvegardes système, les
rapports de crash et les outils de build ; aucun SDK analytique tiers n'est ajouté
par défaut.

## 10. Résilience

Le comportement sûr est l'abstention :

- snapshot absent ou corrompu : session possible sans alertes de zone, état clair ;
- données trop anciennes : avertissement non bloquant selon politique produit ;
- GPS perdu ou imprécis : état dégradé et suspension des alertes ;
- vitesse indisponible : aucune alerte de survitesse ;
- audio indisponible : retour visible, sans boucle de réessai agressive ;
- stockage plein pendant mise à jour : base active conservée ;
- changement d'heure : délais fondés sur l'horloge monotone ;
- crash : aucune reprise silencieuse d'une session sans politique explicite.

## 11. Tests et critères de qualité

### Tests du domaine

- géodésie aux pôles, méridien 180° et petites distances ;
- sens opposé, demi-tour, arrêt et marche lente ;
- hystérésis autour de la limitation ;
- pré-alerte, alerte, sortie et cooldown ;
- trous et duplications de mesures ;
- invariants : jamais d'alerte sans segment fiable, jamais deux alertes principales
  pour le même passage.

### Scénarios dorés multiplateformes

Les mêmes entrées JSON/GPX et sorties attendues sont exécutées par iOS et Android :

- routes parallèles proches ;
- échangeur et bretelle ;
- pont ou tunnel superposé ;
- perte GPS puis reprise ;
- demi-tour avant la zone ;
- ville à faible vitesse ;
- autoroute à vitesse élevée ;
- mesure imprécise ;
- écran verrouillé et passage en arrière-plan.

Les implémentations peuvent être séparées, mais un scénario doit produire les
mêmes décisions métier et codes de raison sur les deux plateformes.

### Tests d'intégration et terrain

- migrations et remplacement atomique de base ;
- permissions refusées, partielles puis réaccordées ;
- audio avec musique, appel et mode silencieux selon les règles produit ;
- service/processus interrompu par l'OS ;
- consommation sur plusieurs appareils et versions ;
- campagne terrain en mode observation avant d'activer les alertes.

Le mode observation calcule ce que le moteur aurait fait sans jouer de son. Les
résultats restent sur l'appareil et sont exportés seulement par une action
explicite du testeur.

## 12. Observabilité locale

Le moteur émet des codes de raison non sensibles : `gps_inaccurate`,
`segment_ambiguous`, `wrong_direction`, `speed_compliant`, `cooldown`, etc. Des
compteurs de session permettent de comprendre le silence sans enregistrer le
trajet. Un écran de diagnostic réservé aux builds internes affiche la chaîne de
décision en temps réel.

## 13. Choix structurants et alternatives

### Applications natives séparées

Choix initial pour maîtriser localisation, arrière-plan, audio et énergie avec
les API officielles. Le domaine est volontairement petit et peut être implémenté
deux fois à partir de contrats communs. Un partage Kotlin Multiplatform ou Rust
n'est envisagé qu'après mesure d'une divergence coûteuse ; il ajouterait une
frontière FFI et une complexité de build trop tôt.

### SQLite + R-Tree

Choix simple, embarqué et inspectable. Room peut gérer les tables Android, mais
les requêtes R-Tree et l'installation du snapshot restent derrière un adaptateur.
Sur iOS, un adaptateur SQLite minimal suffit. Aucun ORM ne traverse le domaine.

### Pas d'IA au MVP

Les règles déterministes répondent au besoin critique et sont testables. Le coach
apporte une valeur ultérieure sans modifier les garanties de l'alerte.

## 14. Références plateforme à suivre pendant l'implémentation

- Apple : [gestion des mises à jour de localisation en arrière-plan](https://developer.apple.com/documentation/corelocation/handling-location-updates-in-the-background)
  et documentation Core Location sur la consommation.
- Android : [services de premier plan de type `location`](https://developer.android.com/develop/background-work/services/fgs/service-types#location),
  [limites de localisation en arrière-plan](https://developer.android.com/develop/sensors-and-location/location/background)
  et permissions associées.
- Guides de publication App Store et Google Play en vigueur au moment de chaque
  release.

Les versions exactes de SDK sont fixées au début de chaque jalon et consignées
dans les fichiers de build ; écrire « SDK actuel » dans l'architecture ne suffit
pas à rendre un build reproductible.
