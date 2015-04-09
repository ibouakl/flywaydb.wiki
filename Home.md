La plupart des développeurs sont habitués à passer une série de commandes SQL de migration des données avant chaque livraison d'une application. Cette approche n'est cependant pas assez pratique, d'ou l'objet de cet article avec une très bonne librairie simple à utiliser pour la migration automatique des données: FlywayDB.

Flywaydb est un outil qui répond à ce besoin pour les bases de données, il est capable de faire la migration automatique des schémas à chaque livraison. il peut nous aider à gagner énormément du temps et en qualité. Flyway permet d’effectuer 2 types de migrations : via des scripts SQL ou via du code Java.

Le but de ce article est de vous présenter le fonctionnement de flyway avec quelques pratiques exemples que vous pouvez utiliser dans le développement de vos projets.
