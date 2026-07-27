# Roadmap produit et technique

Cette roadmap est organisée par preuves à obtenir, pas par quantité de code. Les
estimations sont des ordres de grandeur pour une petite équipe connaissant les
deux plateformes ; elles doivent être recalibrées après le jalon 0.

Produit : **Vatilo — Assistant de conduite**

Organisation éditrice : **liqwee.fr**

Statut du nom : adopté, validation juridique approfondie à terminer avant la bêta

## Principes de pilotage

- Une seule région et une seule source de données pour le MVP.
- iOS et Android partagent contrats et scénarios, pas nécessairement le code.
- Chaque jalon livre une démonstration, des tests et une décision de poursuite.
- Le moteur passe d'abord en observation ; les alertes réelles arrivent après
  mesure des faux positifs.
- Le coach ne concurrence pas la fiabilisation du cœur.
- Les interfaces, builds, jeux de données et supports publics utilisent
  systématiquement le nom **Vatilo**.

## Vue d'ensemble

| Jalon | Résultat | Charge indicative | Porte de sortie |
|---|---|---:|---|
| 0 — Faisabilité | source et appariement validés | 2–4 semaines | données redistribuables et scénarios difficiles concluants |
| 1 — Contrats | moteur exécutable hors mobile | 2–3 semaines | scénarios dorés déterministes |
| 2 — Vertical slice | une zone rejouée sur les deux apps | 3–5 semaines | même décision iOS/Android |
| 3 — Session réelle | cycle de vie et arrière-plan fiables | 3–5 semaines | tests écran verrouillé et interruptions |
| 4 — MVP terrain | alertes silencieuses puis audio | 4–6 semaines | seuil de qualité atteint |
| 5 — Bêta limitée | produit publiable sur un territoire | 4–6 semaines | conformité, énergie et stabilité validées |
| 6 — Version 1 | déploiement progressif | 2–4 semaines | métriques locales et support prêts |

Avec une seule personne travaillant successivement sur les deux plateformes, la
durée calendaire sera sensiblement supérieure à la somme idéale d'une équipe
parallélisée. Les estimations excluent les délais de licence de données, de revue
juridique et de validation des stores.

## Jalon 0 — Faisabilité données et produit

### Objectif

Réduire les deux inconnues susceptibles d'arrêter le projet : la légitimité de
la base et la discrimination du bon segment routier hors ligne.

### Livrables

- fiche de la source : licence, attribution, territoire, fréquence, format,
  corrections et coût ;
- définition officielle de « zone de vigilance » pour le territoire choisi ;
- extracteur produisant un petit snapshot SQLite ;
- corpus de 15 à 30 traces couvrant voies parallèles, échangeurs, tunnels et
  demi-tours ;
- prototype de recherche R-Tree et d'appariement ;
- registre des risques produit, juridiques et techniques ;
- dossier d'identité Vatilo : descripteur, promesse, usages autorisés et
  antériorités restant à approfondir ;

### Critères de sortie

- droit de transformer, embarquer, mettre à jour et redistribuer les données ;
- géométrie, sens et limitation disponibles avec une qualité mesurable ;
- aucune alerte potentielle sur le mauvais segment dans le corpus critique ;
- temps de requête compatible avec un téléphone d'entrée de gamme ;
- recherche professionnelle de similitude Vatilo/Vailo commandée et stratégie de
  dépôt décidée ;
- décision explicite : poursuivre, changer de source ou arrêter.

## Jalon 1 — Contrats et moteur hors mobile

### Objectif

Écrire les règles une fois sous forme de spécifications exécutables avant de
gérer les cycles de vie mobiles.

### Livrables

- schémas versionnés pour snapshot, échantillons et sorties ;
- calculs géodésiques et projection sur polyligne ;
- map matcher déterministe initial ;
- machine d'état d'alerte avec codes de raison ;
- outil CLI de rejeu GPX ;
- scénarios dorés attendus et rapport lisible.

### Critères de sortie

- résultat identique sur plusieurs exécutions ;
- couverture de toutes les transitions de la machine d'état ;
- cas limites du brief présents dans le corpus ;
- aucune dépendance à une UI, au réseau ou à une API mobile.

## Jalon 2 — Tranche verticale iOS et Android

### Objectif

Prouver la structure avec le plus petit flux de bout en bout : un GPX embarqué,
une base miniature, une décision visible, sans suivi réel en arrière-plan.

### Livrables

- squelettes SwiftUI et Compose ;
- adaptateurs SQLite ;
- implémentations du même contrat moteur ;
- écran interne montrant échantillon, segment, règle et raison ;
- CI locale : compilation, tests unitaires et scénarios dorés.

### Critères de sortie

- parité des résultats iOS/Android ;
- architecture de dépendances vérifiée ;
- aucun framework dans le domaine ;
- revue du coût de la double implémentation avant d'envisager du code partagé.

## Jalon 3 — Session de conduite réelle

### Objectif

Fiabiliser permissions, localisation, arrêt et reprise avant d'émettre une
alerte.

### Livrables

- bouton Démarrer/Arrêter et indicateur de suivi incontestable ;
- services Core Location et Fused Location Provider ;
- service Android de premier plan et notification ;
- configuration iOS de localisation en arrière-plan ;
- modes énergétiques Croisière, Approche et Dégradé ;
- tests permissions, écran verrouillé, interruption et reprise ;
- protocole de mesure batterie sur appareils physiques.

### Critères de sortie

- aucune session invisible ou impossible à arrêter ;
- comportement documenté quand l'OS suspend ou tue le processus ;
- GPS dégradé entraînant l'abstention ;
- budget énergétique provisoire établi sur plusieurs appareils.

## Jalon 4 — MVP terrain en observation

### Objectif

Mesurer la qualité en conditions réelles avant de distraire le conducteur.

### Livrables

- interface principale minimale ;
- exécution du moteur en observation, sans audio dans un premier temps ;
- compteurs locaux de décisions et codes d'abstention ;
- export manuel de diagnostic pour testeurs consentants ;
- installation atomique d'un snapshot signé ;
- politique de fraîcheur des données ;
- pré-alerte et alerte activables pour la seconde partie du test.

### Critères de sortie

Les seuils chiffrés sont fixés à la fin du jalon 0, après connaissance des
données. Ils couvrent au minimum :

- zéro faux positif toléré sur le corpus de routes parallèles et échangeurs ;
- taux de détection sur zones valides ;
- distance/temps d'anticipation et variance ;
- alertes dupliquées par passage ;
- consommation par heure, écran éteint ;
- crashs et sessions bloquées.

Une moyenne globale ne masque jamais les scénarios critiques.

## Jalon 5 — Bêta limitée

### Objectif

Transformer le prototype fiable en produit distribuable à un petit groupe.

### Livrables

- onboarding permissions et explication claire de l'usage ;
- fiche store **Vatilo — Assistant de conduite**, icône et captures conformes au
  positionnement ;
- réglages essentiels : voix/bip, volume, thème et anticipation dans une plage
  sûre ;
- accessibilité, localisation linguistique et gestion des erreurs ;
- écran données : version, source, fraîcheur, attribution et mise à jour ;
- suppression locale et politique de confidentialité ;
- analyse de menaces, avis juridique et dossier de revue store ;
- marque, domaines et identifiants de publication contrôlés ;
- batterie d'essais terrain sur matrice d'appareils ;
- procédure de retrait rapide d'un snapshot défectueux.

### Critères de sortie

- aucun problème critique de sécurité, confidentialité ou cycle de vie ;
- qualité et énergie dans les seuils décidés ;
- promesse marketing cohérente avec le comportement réel ;
- source et mises à jour opérables dans la durée.

## Jalon 6 — Version 1 et déploiement progressif

### Objectif

Publier avec un rayon d'exposition limité et une possibilité de revenir en
arrière côté données.

### Livrables

- builds de production reproductibles et signés ;
- déploiement par paliers ;
- FAQ et canal de support sans collecte de trajet ;
- tableau de version des snapshots ;
- procédure d'incident et de révocation ;
- bilan post-lancement fondé sur retours volontaires et données non sensibles.

### Critères de sortie

- stabilité sur chaque palier avant élargissement ;
- absence de régression sur le corpus doré ;
- décision documentée sur le prochain territoire ou la prochaine fonction.

## Après la version 1

Ordre recommandé :

1. améliorer les outils de données et la couverture ;
2. ajouter CarPlay/Android Auto seulement après validation des règles plateforme ;
3. introduire un coach local à base de statistiques explicables ;
4. tester les conseils en fin de trajet, jamais pendant une situation critique ;
5. n'envisager un modèle local que face à un bénéfice mesuré ;
6. étendre territoire par territoire avec revue de données et conformité dédiée.

## Backlog explicitement différé

- compte et synchronisation ;
- carte complète et navigation ;
- signalements communautaires ;
- classement ou gamification ;
- SDK analytics et attribution publicitaire ;
- réglage par l'utilisateur d'une « tolérance » de vitesse ;
- enregistrement permanent des traces GPS.

Ces éléments changeraient les garanties de simplicité ou de confidentialité et
nécessitent une nouvelle décision d'architecture, pas une simple user story.

## Première itération concrète

La première itération ne crée pas encore les apps. Elle doit produire :

1. une fiche de décision sur la source de données ;
2. cinq zones représentatives dans un snapshot miniature ;
3. cinq GPX difficiles avec résultat attendu ;
4. une requête spatiale mesurée ;
5. un rapport go/no-go d'une page.

Cette tranche rend le risque visible à faible coût et fournit les fixtures du
futur moteur.
