Pour cet exercice challenge, nous nous sommes retrouvés jeudi dans l'après-midi.
 (
Pour implémenter la reconnaissance d'expressions en postfixé, nous sommes d'abord partis par de l'analyse caractère par caractère d'une expression chaînée : si on croisait un symbole, on effectuait l'opération associée, et les nombres étaient empilés. L'idée de comparer les symboles avec leur code ASCII a porté ses fruits, car il nous a permis de déterminer des intervalles de travail (tout caractère non-situé dans l'intervalle donnait une erreur).

Cependant, en cas de chaîne vide ou de chaîne ayant une syntaxe incorrecte, notre programme fonctionnait mal, c'est pourquoi il aura fallu revoir l'ordre des instructions pour prévoir ce genre d'erreur.
De même, nous avions oublié le cas où notre pile contient plusieurs éléments (donc lorsque des nombres sont en trop).

Finalement, notre algorithme fonctionne désormais à merveille, dans les cas :
- chaînes correctement rédigées (cf les exemples de l'énoncé)
- chaînes ayant des symboles ou chiffres supplémentaires
- chaîne vide
- chaîne ayant un caractère invalide (comme $)

Il reste néanmoins des améliorations à faire : par exemple, la prise en charge de nombre plus grands que 9 (et donc séparation avec le caractère " " et non caractère par caractère comme c'est le cas actuellement).