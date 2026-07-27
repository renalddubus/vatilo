# Vatilo

**Vatilo — Assistant de conduite**

Organisation éditrice : **liqwee.fr**

Vatilo est un assistant de conduite local, silencieux par défaut et respectueux
de la vie privée. Il aide le conducteur à respecter les limitations à l'approche
de zones de vigilance. Il ne doit ni se présenter ni fonctionner comme un
avertisseur de radars.

## Documents de référence

- [Architecture](docs/ARCHITECTURE.md) : périmètre, composants, flux, données,
  sécurité, batterie et stratégie de tests.
- [Roadmap](docs/ROADMAP.md) : étapes de validation, MVP, bêta terrain et suites.
- [Identité produit](docs/NOM-PRODUIT.md) : décision de marque, règles d'usage et
  contrôles restant à effectuer.

## Décisions structurantes

1. Deux applications natives, Swift/SwiftUI et Kotlin/Compose.
2. Un moteur déterministe, indépendant de l'interface et de toute IA.
3. Aucun serveur requis pour conduire ; les mises à jour de données restent
   facultatives et sont installées sous forme de snapshots signés.
4. Aucun historique GPS brut pour le coach : seulement des agrégats locaux,
   effaçables et à durée de conservation limitée.
5. Une première version limitée à un territoire et à une source de données dont
   la licence, la fraîcheur et la qualité sont validées.
6. **Vatilo** est le nom du produit ; **Assistant de conduite** est son
   descripteur public.
7. **liqwee.fr** est l'organisation éditrice ; son domaine inversé `fr.liqwee`
   préfixe les identifiants des applications.

## Prochaine décision

Avant d'écrire les applications, il faut réaliser le **jalon 0** de la roadmap :
valider la source de données et démontrer, sur des traces GPX difficiles, que le
bon segment de route peut être identifié hors ligne. C'est le principal risque
du produit.
