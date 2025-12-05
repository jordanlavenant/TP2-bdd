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

## 2. Jointures et requêtes d’existence ou de comparaison

### A

```sql
SELECT *
FROM vin NATURAL JOIN viticulteur;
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
SELECT * FROM buveur NATURAL JOIN viticulteur;
```

Le résultat est vide car il n'y a pas d'attribut commun entre les deux relations `buveur` et `viticulteur`.

Malgré les insertions supplémentaires effectuées dans la table `buveur`, avec des entités ayant le même `nom` et `prénom` qu'une occurence de la table `viticulteur`, il n'y a toujours pas d'attribut commun entre les deux relations. En effet, les attributs `nom` et `prénom` ne sont pas suffisants pour établir une jointure naturelle entre les deux tables, car ils ne sont pas définis comme des clés primaires ou étrangères dans ce contexte.

### D

```sql
ALTER TABLE buveur RENAME ville TO b_ville;
ALTER TABLE viticulteur RENAME ville TO v_ville;
```

### 1. Numéros et noms des différents viticulteurs qui proposent des vins de 'LOIRE' de millesime 1993. (Réponse: 1 tuple)

(Exprimer les jointures dans la clause `WHERE`, `FROM` et `AND` le cas échéant)

```sql
SELECT DISTINCT n_viticulteur, nom FROM viticulteur NATURAL JOIN vin WHERE region = 'LOIRE' AND millesime = 1993;
```

### 2. Numéros et noms des buveurs ayant commandé un vin de cru 'POMMARD' (Réponse: 4 tuples)

```sql
SELECT n_buveur, nom FROM buveur NATURAL JOIN commande NATURAL JOIN vin WHERE cru = 'POMMARD';
```

### 3. Noms des viticulteurs à qui le buveur 'DUPOND' a commandé du vin (Réponse: 2 tuples)

```sql
SELECT DISTINCT v.nom
FROM viticulteur v
INNER JOIN vin w ON v.n_viticulteur = w.n_viticulteur
NATURAL JOIN commande c
INNER JOIN buveur b ON c.n_buveur = b.n_buveur
WHERE b.nom = 'DUPOND';
```

### 4. Numéros et noms des viticulteurs qui habitent la même ville qu’un de leurs clients (Réponse: 1 tuple)

```sql
SELECT DISTINCT v.n_viticulteur, v.nom
FROM viticulteur v
INNER JOIN vin w ON v.n_viticulteur = w.n_viticulteur
NATURAL JOIN commande c
INNER JOIN buveur b ON c.n_buveur = b.n_buveur
WHERE v.v_ville = b.b_ville;
```

### 5. Numéros et noms des buveurs qui n’ont rien commandé. Vous exprimerez cette requête de 3 façons : (Réponse: 8 tuples)

#### (a) en testant l’appartenance (ou pas) à un ensemble Hint: (NOT) IN ou EXCEPT

```sql
SELECT DISTINCT n_buveur, nom FROM BUVEUR
WHERE n_buveur NOT IN (
	SELECT n_buveur FROM commande
);
```

#### (b) en testant les propriétés que certains attributs doivent vérifier Hint: (NOT) EXISTS ou ALL (ANY)

```sql
SELECT n_buveur, nom
FROM buveur b
WHERE NOT EXISTS (
    SELECT n_buveur
    FROM commande c
    WHERE c.n_buveur = b.n_buveur
);
```

#### (c) en testant le résultat d’une jointure externe Hint:[LEFT/RIGHT] OUTER JOIN

```sql
SELECT DISTINCT b.n_buveur, b.nom
FROM buveur b LEFT JOIN commande c ON b.n_buveur = c.n_buveur WHERE c.n_buveur IS NULL;
```

### 6. Liste des crus qui ont été commandés mais pas en quantité supérieure ou égale à 12 (Réponse: 3 tuples)

```sql
SELECT DISTINCT cru
FROM vin
NATURAL JOIN commande
WHERE cru NOT IN (
    SELECT cru
    FROM vin
    NATURAL JOIN commande
    WHERE c_qte >= 12
);
```

### 7. Numéros et noms des buveurs qui n’ont commandé que des vins de la région de 'BOURGOGNE', en utilisant les approches a) et b) présentées précédemment. (Réponse: 3 tuples)

#### (a)

```sql
SELECT DISTINCT n_buveur, nom
FROM buveur
NATURAL JOIN commande
NATURAL JOIN vin v
WHERE v.region = 'BOURGOGNE' AND n_buveur NOT IN (
SELECT n_buveur FROM commande NATURAL JOIN vin WHERE region <> 'BOURGOGNE'
);
```

#### (b)

```sql
SELECT DISTINCT n_buveur, nom
FROM buveur b
WHERE EXISTS (
	SELECT 1
	FROM commande c
	NATURAL JOIN vin v
	WHERE c.n_buveur = b.n_buveur AND v.region = 'BOURGOGNE'
)
AND NOT EXISTS (
	SELECT 1
	FROM commande c
	NATURAL JOIN vin v
	WHERE c.n_buveur = b.n_buveur AND v.region <> 'BOURGOGNE'
);
```

### 8. Numéros et noms des buveurs qui n’ont commandé que des vins des régions de 'BOURGOGNE' et de 'BORDEAUX', en utilisant les approches a) et b) présentées précédemment.(Réponse: 1 tuples)

#### (a)

```sql
SELECT DISTINCT n_buveur, nom
FROM buveur
NATURAL JOIN commande
NATURAL JOIN vin v
WHERE region = 'BOURGOGNE'
AND n_buveur IN (
	SELECT DISTINCT n_buveur
	FROM buveur
	NATURAL JOIN commande
	NATURAL JOIN vin
	WHERE region = 'BORDEAUX'
)
AND n_buveur NOT IN (
	SELECT DISTINCT n_buveur
	FROM buveur
	NATURAL JOIN commande
	NATURAL JOIN vin
	WHERE region NOT IN ('BOURGOGNE', 'BORDEAUX')
);
```

#### (b)

```sql
SELECT DISTINCT n_buveur, nom
FROM buveur
NATURAL JOIN commande
NATURAL JOIN vin v
WHERE region = 'BOURGOGNE'
AND n_buveur IN (
	SELECT DISTINCT n_buveur
	FROM buveur
	NATURAL JOIN commande
	NATURAL JOIN vin
	WHERE region = 'BORDEAUX'
)
EXCEPT
SELECT DISTINCT n_buveur, nom
FROM buveur
NATURAL JOIN commande
NATURAL JOIN vin
WHERE region NOT IN ('BOURGOGNE', 'BORDEAUX');
```

### 9. Liste des villes dans lesquelles se trouvent soit un viticulteur soit un buveur. (Réponse: 17 tuples)

```sql
SELECT DISTINCT v_ville
FROM viticulteur
UNION
SELECT DISTINCT b_ville
FROM buveur;
```

## 3. Fonctions de calcul et agrégats

### 1. Nombre de crus différents (Réponse: 13 tuple)

```sql
SELECT COUNT(DISTINCT cru) FROM vin;
```

### 2. Quantité totale des vins livrés en 2001. Utilisez l’opérateur BETWEEN dans une première requête et la fonction EXTRACT() dans une seconde requête (Réponse: 24 tuples)

```sql
SELECT SUM(l_qte) FROM livraison
WHERE l_date
BETWEEN '01-01-2001' AND '31-12-2001';
```

```sql
SELECT SUM(l_qte) FROM livraison
WHERE EXTRACT(YEAR FROM l_date) = 2001;
```

### 3. Nombre de vins différents de chaque région. Affichez le nombre de vins dans une colonne nommée 'nombre de vins' (Réponse: LOIRE:6, CHAMPAGNE:2, BORDEAUX:5, BOURGOGNE:4)

```sql
SELECT COUNT(n_vin) nombre, region
FROM vin
GROUP BY region;
```

### 4. Nombre de vins différents produits par chaque viticulteur. Affichez le numéro et le nom de chaque viticulteur puis nombre de vins produits dans une colonne nommée 'nombre de vins' et ordonnez le résultat en fonction du nombre de vins produits (Réponse: 8 viticulteurs produisent 1 vin, 3 viticulteurs produisent 2 vins et 1 viticulteur produit 3 vin)

```sql
SELECT v.n_viticulteur, v.nom, COUNT(DISTINCT n_vin) AS "nombre de vins"
FROM viticulteur v
INNER JOIN vin ON v.n_viticulteur = vin.n_viticulteur
GROUP BY v.n_viticulteur, v.nom
ORDER BY "nombre de vins";
```

### 5. Quantité de vin moyenne commandée pour chaque buveur habitant 'PARIS'. Affichez le numéro et le nom de chaque buveur puis la quantité de vin moyenne commandée dans une colonne 'quantite moyenne commandée' (Réponse: MAURY:12,DUPONT:6, GAUTHIER:12)

```sql
SELECT b.nom, AVG(c.c_qte) moyenne_commandée
FROM buveur b
NATURAL JOIN commande c
WHERE b.b_ville = 'PARIS'
GROUP BY b.n_buveur, b.nom;
```

### 6. Quantité de vin totale commandée pour chaque buveur dont la quantité de vin moyenne commandée est supérieure ou égale à 12. Affichez le numéro et le nom de chaque buveur puis la quantité de vin totale commandée dans une colonne 'quantite totale commandée' (Réponse: GAUTHIER:12, MAURY:24, FRADET:30)

```sql
SELECT b.n_buveur, nom, SUM(c.c_qte) "quantite totale commandée"
FROM buveur b
NATURAL JOIN commande c
GROUP BY b.n_buveur
HAVING AVG(c.c_qte) >= 12;
```

### 7. Numéros et noms des viticulteurs qui produisent au moins deux vins de crus différents. Affichez le numéro et le nom de chaque viticulteur puis le nombre total de vins produits dans une colonne 'nombre de vins produits' (Réponse: VALLE:3, COULIS DUTHEIL:2, PARENT:2,MEDEVILLE:2)

```sql
SELECT n_viticulteur, nom, COUNT(a.cru) "nombre de vins produits"
FROM viticulteur
NATURAL JOIN vin a
WHERE n_viticulteur IN (
	SELECT n_viticulteur
	FROM viticulteur
	NATURAL JOIN vin b
	WHERE a.cru <> b.cru
)
GROUP BY n_viticulteur, nom;
```

### 8. Nombre de villes différentes chez les personnes enregistrées dans la table buveur

```sql
SELECT COUNT(DISTINCT b_ville)
FROM buveur;
```

### 9. Quantité totale des vins commandés en 2002

```sql
SELECT SUM(c_qte) FROM commande
WHERE EXTRACT(YEAR FROM c_date) = 2002;
```

### 10. Nombre de viticulteurs différents de chaque région. Affichez le nombre de viticulteurs dans une colonne nommée 'nombre de viticulteurs'

```sql
SELECT COUNT(DISTINCT v.n_viticulteur) AS "nombre de viticulteurs", w.region
FROM viticulteur v
NATURAL JOIN vin w
GROUP BY w.region;
```

### 11. Nombre de vins différents commandés par chaque buveur. Affichez le numéro et le nom de chaque buveur puis le nombre de vins commandés dans une colonne nommée 'nombre de vins commandés'. Faites la requête en intégrant dans un premier temps les buveurs qui n'ont rien commandé, puis en les éliminant dans un second temps

#### (a)

```sql
SELECT DISTINCT b.n_buveur, b.nom, COUNT(c.n_vin) "nombre de vins commandés"
FROM buveur b
LEFT JOIN commande c ON b.n_buveur = c.n_buveur
GROUP BY b.n_buveur, b.nom;
```

#### (b)

```sql
SELECT DISTINCT b.n_buveur, b.nom, COUNT(c.n_vin) "nombre de vins commandés"
FROM buveur b
NATURAL JOIN commande c
GROUP BY b.n_buveur, b.nom;
```

### 12. Quantité de vin moyenne vendue pour chaque viticulteur de la région 'BOURGOGNE'. Affichez le numéro et le nom de chaque viticulteur puis la quantité de vin moyenne vendue dans une colonne "quantité moyenne vendue"

```sql
SELECT v.n_viticulteur, v.nom, AVG(c.c_qte) "quantité moyenne vendue"
FROM viticulteur v
NATURAL JOIN vin w
NATURAL JOIN commande c
WHERE w.region = 'BOURGOGNE'
GROUP BY v.n_viticulteur, v.nom;
```

### 13. Quantité de vin totale vendue pour chaque viticulteur dont la quantité de vin moyenne vendue est supérieure ou égale à 12. Affichez le numéro et le nom de chaque viticulteur puis la quantité de vin totale vendue dans une colonne “quantité totale vendue”

```sql
SELECT v.n_viticulteur, v.nom, SUM(c.c_qte) "quantité totale vendue"
FROM viticulteur v
NATURAL JOIN vin w
NATURAL JOIN commande c
GROUP BY v.n_viticulteur
HAVING AVG(c.c_qte) >= 12;
```

### 14. Numéros et noms des buveurs qui ont commandé au moins deux vins de crus différents. Affichez le numéro et le nom de chaque buveur puis le nombre total de vins commandés dans une colonne “nombre de vins commandés”

```sql
SELECT n_buveur, nom, COUNT(DISTINCT a.cru) "nombre de vins commandés"
FROM buveur
NATURAL JOIN commande
NATURAL JOIN vin a
WHERE n_buveur IN (
	SELECT n_buveur
	FROM buveur
	NATURAL JOIN commande
	NATURAL JOIN vin b
	WHERE a.cru <> b.cru
)
GROUP BY n_buveur, nom
```

### 15. Numéros et noms des buveurs qui ont commandé au moins deux vins de crus différents de la même région. Affichez le numéro et le nom de chaque buveur puis la région et le nombre total de vins commandés par région dans une colonne “nombre de vins commandés”

```sql
SELECT n_buveur, nom, a.region, COUNT(DISTINCT a.cru) "nombre de vins commandés"
FROM buveur
NATURAL JOIN commande
NATURAL JOIN vin a
WHERE n_buveur IN (
	SELECT n_buveur
	FROM buveur
	NATURAL JOIN commande
	NATURAL JOIN vin b
	WHERE a.cru <> b.cru AND a.region = b.region
)
GROUP BY n_buveur, nom, a.region
```
