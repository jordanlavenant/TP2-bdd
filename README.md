# TP 2 : Langage de manipulation de données

LAVENANT Jordan - APP3 IIM

## 1. Projections et restrictions

### 1. Liste des noms des buveurs

```sql
SELECT nom FROM buveur;
```

### 2. Liste des différentes villes où habitent les viticulteurs triée par ordre alphabétique décroissant

```sql
SELECT DISTINCT ville FROM viticulteur ORDER BY ville DESC;
```

### 3. Liste des numéros de commande et de la quantité associée pour les commandes dont la quantité est comprise entre 6 et 15 (bornes comprises)

```sql
SELECT n_commande, c_qte FROM commande WHERE c_qte >= 6 AND c_qte <= 15;
```

### 4. Liste des commandes livrées aprés le 25/12/2002

```sql
SELECT n_commande, l_date FROM livraison WHERE l_date > '25-12-2002';
```

### 5. Numéros, crus et régions des vins dont la région commence par 'BO' ou se termine par 'NE'

```sql
SELECT n_vin, cru, region FROM vin WHERE region LIKE 'BO%NE';
```

## 2. Jointures et requˆetes d’existence ou de comparaison

### A

```sql
SELECT *
FROM vin NATURAL JOIN viticulteur ;
```

La jointure s'effectue l'attribut `n_viticulteur`

Le schéma du réusltat de cette requête permet de visualiser les informations du viticulteur associé au vin.

### B

```sql
SELECT *
FROM vin , viticulteur vit
WHERE vin . n_viticulteur = vit . n_viticulteur;
```

### C

```sql
SELECT * FROM buveur NATURAL JOIN viticulteur ;
```

Le résultat est vide car il n'y a pas d'attribut commun entre les deux relations `buveur` et `viticulteur`.

Malgré les insertions supplémentaires effectuées dans la table `buveur`, avec des entités ayant le même `nom` et `prénom` qu'une occurence de la table `viticulteur`, il n'y a toujours pas d'attribut commun entre les deux relations. En effet, les attributs `nom` et `prénom` ne sont pas suffisants pour établir une jointure naturelle entre les deux tables, car ils ne sont pas définis comme des clés primaires ou étrangères dans ce contexte.

### D

```sql
ALTER TABLE buveur RENAME ville TO b_ville ;
ALTER TABLE viticulteur RENAME ville TO v_ville ;
```

### 1. Numéros et noms des différents viticulteurs qui proposentdes vins de 'LOIRE' de millesime 1993. (Réponse: 1 tuple)

(Exprimer les jointures dans la clause `WHERE`, `FROM` et `AND` le cas échéant)

```sql

```

### 2. Numéros et noms des buveurs ayant commandé un vin de cru 'POMMARD' (Réponse: 4 tuples)

```sql

```

### 3. Noms des viticulteurs à qui le buveur 'DUPOND' a commandé du vin (Réponse: 2 tuples)

```sql

```

### 4. Numéros et noms des viticulteurs qui habitent la même ville qu’un de leurs clients (Réponse: 1 tuple)

```sql

```

### 5. Numéros et noms des buveurs qui n’ont rien commandé. Vous exprimerez cette requête de 3 façons : (Réponse: 8 tuples)

#### (a) en testant l’appartenance (ou pas) à un ensemble Hint: (NOT) IN ou EXCEPT

```sql

```

#### (b) en testant les propriétés que certains attributs doivent vérifier Hint: (NOT) EXISTS ou ALL (ANY)

```sql

```

#### (c) en testant le résultat d’une jointure externe Hint:[LEFT/RIGHT] OUTER JOIN

```sql

```

### 6. Liste des crus qui ont été commandés mais pas en quantité supérieure ou égale à 12 (Réponse: 3 tuples)

```sql

```

### 7. Numéros et noms des buveurs qui n’ont commandé que des vins de la région de ’BOURGOGNE’, en utilisant les approches a) et b) présentées précédemment. (Réponse: 3 tuples)

```sql

```

### 8. Numéros et noms des buveurs qui n’ont commandé que des vins des régions de 'BOURGOGNE' et de 'BORDEAUX', en utilisant les approches a) et b) présentées précédemment.(Réponse: 1 tuples)

```sql

```

### 9. Liste des villes dans lesquelles se trouvent soit un viticulteur soit un buveur. (Réponse: 17 tuples)

```sql

```

## 3. Fonctions de calcul et agrégats

### 1. Nombre de crus différents (Réponse: 13 tuple)

```sql

```

### 2. Quantité totale des vins livrés en 2001. Utilisez l’opérateur BETWEEN dans une première requête et la fonction EXTRACT () dans une seconde requête (Réponse: 24 tuples)

```sql

```

### 3. Nombre de vins différents de chaque région. Affichez le nombre de vins dans une colonne nommée 'nombre de vins' (Réponse: LOIRE:6, CHAMPAGNE:2, BORDEAUX:5, BOURGOGNE:4)

```sql

```

### 4. Nombre de vins différents produits par chaque viticulteur. Affichez le numéro et le nom de chaque viticulteur puis nombre de vins produits dans une colonne nommée 'nombre de vins' et ordonnez le résultat en fonction du nombre de vins produits (Réponse: 8 viticulteurs produisent 1 vin, 3 viticulteurs produisent 2 vins et 1 viticulteur produit 3 vin)

```sql

```

### 5. Quantité de vin moyenne commandée pour chaque buveur habitant 'PARIS'. Affichez le numéro et le nom de chaque buveur puis la quantité de vin moyenne commandée dans une colonne 'quantite moyenne commandée' (Réponse: MAURY:12,DUPONT:6, GAUTHIER:12)

```sql

```

### 6. Quantité de vin totale commandée pour chaque buveur dont la quantité de vin moyenne commandée est supérieure ou égale à 12. Affichez le numéro et le nom de chaque buveur puis la quantité de vin totale commandée dans une colonne 'quantite totale commandée' (Réponse: GAUTHIER:12, MAURY:24, FRADET:30)

```sql

```

### 7. Numéros et noms des viticulteurs qui produisent au moins deux vins de crus différents. Affichez le numéro et le nom de chaque viticulteur puis le nombre total de vins produits dans une colonne 'nombre de vins produits' (Réponse: VALLE:3, COULIS DUTHEIL:2, PARENT:2,MEDEVILLE:2)

```sql

```

### 8. Nombre de villes différentes chez les personnes enregistrées dans la table buveur

```sql

```

### 9. Quantité totale des vins commandés en 2002

```sql

```

### 10. Nombre de viticulteurs différents de chaque région. Affichez le nombre de viticulteurs dans une colonne nommée 'nombre de viticulteurs'

```sql

```

### 11. Nombre de vins différents commandés par chaque buveur. Affichez le numéro et le nom de chaque buveur puis le nombre de vins commandés dans une colonne nommée 'nombre de vins commandés'. Faites la requête en intégrant dans un premier temps les buveurs qui n'ont rien commandé, puis en les éliminant dans un second temps

```sql

```

### 12. Quantité de vin moyenne vendue pour chaque viticulteur de la région 'BOURGOGNE'. Affichez le numéro et le nom de chaque viticulteur puis la quantité de vin moyenne vendue dans une colonne "quantité moyenne vendue"

```sql

```

### 13. Quantité de vin totale vendue pour chaque viticulteur dont la quantité de vin moyenne vendue est supérieure ou égale à 12. Affichez le numéro et le nom de chaque viticulteur puis la quantité de vin totale vendue dans une colonne “quantité totale vendue”

```sql

```

### 14. Numéros et noms des buveurs qui ont commandé au moins deux vins de crus différents. Affichez le numéro et le nom de chaque buveur puis le nombre total de vins commandés dans une colonne “nombre de vins commandés”

```sql

```

### 15. Numéros et noms des buveurs qui ont commandé au moins deux vins de crus différents de la même région. Affichez le numéro et le nom de chaque buveur puis la région et le nombre total de vins commandés par région dans une colonne “nombre de vins commandés”

```sql

```
