# Guide de Référence AMPL - Syntaxe Complète

## Table des Matières
1. [Commentaires](#commentaires)
2. [Paramètres](#paramètres)
3. [Variables](#variables)
4. [Objectifs](#objectifs)
5. [Contraintes](#contraintes)
6. [Expressions Mathématiques](#expressions-mathématiques)
7. [Ensembles et Indices](#ensembles-et-indices)
8. [Sommes et Produits](#sommes-et-produits)
9. [Commandes](#commandes)
10. [Bloc de Données](#bloc-de-données)
11. [Fonctions Mathématiques](#fonctions-mathématiques)
12. [Opérateurs de Comparaison](#opérateurs-de-comparaison)

---

## Commentaires

Les commentaires en AMPL commencent par `#` et s'étendent jusqu'à la fin de la ligne.

```ampl
# Ceci est un commentaire
param c := 100;  # Commentaire en fin de ligne
```

---

## Paramètres

Les paramètres sont des valeurs constantes définies avant la résolution.

### Syntaxe de base
```ampl
param nom_param := valeur;
```

### Paramètres indexés
```ampl
param a {2..17};              # Paramètre indexé de 2 à 17
param b {1..n};                # Paramètre indexé de 1 à n
param matrice {1..m, 1..n};    # Paramètre à deux dimensions
```

### Définition de paramètres
```ampl
param c := 100;                # Paramètre scalaire
param c10 := 12.3/752.3;       # Paramètre avec expression
```

### Bloc de données pour paramètres
```ampl
data;

param a:=
 2       17.505
 3       11.275
 4      214.228
 ;
```

---

## Variables

Les variables sont les quantités à optimiser.

### Syntaxe de base
```ampl
var nom_variable;                    # Variable sans contrainte
var x1;                              # Variable simple
var x2 >= 0, <= 10;                  # Variable avec bornes
var a >= 1;                          # Variable avec borne inférieure
var b >= 1, <= 40;                   # Variable avec bornes supérieure et inférieure
```

### Variables indexées
```ampl
var x {1..4} >= 1, <= 5;            # Tableau de variables indexées
var x {1..n};                        # Tableau de n variables
var matrice {1..m, 1..n};           # Matrice de variables
```

### Variables définies (définies par une expression)
```ampl
var y1 = x[2] + x[3] + 41.6;        # Variable définie par une expression
var c1 = .024*x[4] - 4.62;          # Variable définie
var b = 10*a;                        # Variable définie en fonction d'une autre
```

### Types de variables
```ampl
var a integer >= 1;                  # Variable entière
var x binary;                        # Variable binaire (0 ou 1)
```

---

## Objectifs

### Minimisation
```ampl
minimize nom_objectif: expression;
minimize f: c*(x2-x1^2)^2 + (1-x1)^2;
minimize obj: x[1]*x[4]*(x[1] + x[2] + x[3]) + x[3];
```

### Maximisation
```ampl
maximize nom_objectif: expression;
maximize monobjectif: -100*a;
maximize monobjectif: -100*a + b;
```

### Objectif multi-lignes
```ampl
minimize obj:
   -5.843e-7*y17 + 1.17e-4*y14 + 2.358e-5*y13
   + 1.502e-6*y16 + .0321*y12 + .004324*y5;
```

---

## Contraintes

### Syntaxe de base
```ampl
subject to nom_contrainte: expression opérateur valeur;
s.t. nom_contrainte: expression opérateur valeur;  # Abréviation
```

### Contraintes d'inégalité
```ampl
subject to const: x1^2 + x2^2 - 1.5 <= 0;           # Inférieur ou égal
s.t. con1: 1.5*x[2] - x[3] >= 0;                    # Supérieur ou égal
s.t. macontrainte: b*cos(a) <= 2;
```

### Contraintes d'égalité
```ampl
subject to constr2: sum {i in 1..4} x[i]^2 = 40;    # Égalité
s.t. monautrecontrainte: b/a = 10;
```

### Contraintes indexées
```ampl
s.t. con14: y2 - a[2] >= 0;
s.t. con15: y3 - a[3] >= 0;
```

---

## Expressions Mathématiques

### Opérateurs arithmétiques
```ampl
x + y          # Addition
x - y          # Soustraction
x * y          # Multiplication
x / y          # Division
x ^ n          # Puissance (x à la puissance n)
```

### Exemples d'expressions
```ampl
c*(x2-x1^2)^2 + (1-x1)^2
x[1]*x[4]*(x[1] + x[2] + x[3]) + x[3]
.024*x[4] - 4.62
.0003535*x[1]^2 + .5311*x[1] + .08705*y2*x[1]
```

### Notation scientifique
```ampl
-5.843e-7      # -5.843 × 10^-7
1.17e-4         # 1.17 × 10^-4
```

---

## Ensembles et Indices

### Définition d'ensembles
```ampl
set S := 1..10;                    # Ensemble de 1 à 10
set I := 1..n;                     # Ensemble de 1 à n
```

### Utilisation d'indices
```ampl
var x {1..4};                      # Variables indexées de 1 à 4
param a {2..17};                   # Paramètres indexés de 2 à 17
x[1]                               # Accès à l'élément 1
x[i]                               # Accès à l'élément i
```

---

## Sommes et Produits

### Somme
```ampl
sum {i in 1..4} x[i]               # Somme de x[1] à x[4]
sum {i in 1..n} x[i]^2             # Somme des carrés
sum {i in 1..4} x[i]^2 = 40        # Dans une contrainte
```

### Produit
```ampl
prod {i in 1..4} x[i]              # Produit de x[1] à x[4]
prod {i in 1..4} x[i] >= 25        # Dans une contrainte
```

### Sommes multiples
```ampl
sum {i in 1..m} sum {j in 1..n} x[i,j]
```

---

## Commandes

### Initialisation de variables
```ampl
let x1 := 1.9;                     # Initialiser x1 à 1.9
let x2 := 2;                       # Initialiser x2 à 2
let x[1] := 1;                     # Initialiser un élément indexé
let x[2] := 5;
```

### Résolution
```ampl
solve;                             # Résoudre le problème d'optimisation
```

### Affichage
```ampl
display x1;                        # Afficher la valeur de x1
display x2;                        # Afficher la valeur de x2
display x;                         # Afficher toutes les valeurs de x
display obj;                       # Afficher la valeur de l'objectif
display obj - 17.0140173;          # Afficher une expression
display _varname, _var;            # Afficher noms et valeurs de toutes les variables
```

### Impression formatée
```ampl
printf "optimal solution as starting point \n";
printf "Valeur de x: %f\n", x;
```

---

## Bloc de Données

Le bloc `data` permet de séparer les données du modèle.

```ampl
data;

param a:=
 2       17.505
 3       11.275
 4      214.228
 5        7.458
 ;

param b:=
 2     1053.6667
 3       35.03
 4      665.585
 ;
```

### Format de données tabulaire
```ampl
data;

param matrice:
   1    2    3 :=
1  10   20   30
2  40   50   60
3  70   80   90
;
```

---

## Fonctions Mathématiques

### Fonctions trigonométriques
```ampl
cos(x)          # Cosinus
sin(x)          # Sinus
tan(x)          # Tangente
acos(x)         # Arc cosinus
asin(x)         # Arc sinus
atan(x)         # Arc tangente
```

### Fonctions exponentielles et logarithmiques
```ampl
exp(x)          # Exponentielle (e^x)
log(x)          # Logarithme naturel
log10(x)        # Logarithme base 10
```

### Fonctions de valeur absolue et signe
```ampl
abs(x)          # Valeur absolue
sign(x)         # Signe (-1, 0, ou 1)
```

### Fonctions de plancher et plafond
```ampl
floor(x)        # Partie entière inférieure
ceil(x)         # Partie entière supérieure
```

### Exemples d'utilisation
```ampl
s.t. macontrainte: b*cos(a) <= 2;
var y = exp(x);
var z = log(x);
```

---

## Opérateurs de Comparaison

```ampl
=               # Égalité (dans les contraintes)
<=              # Inférieur ou égal
>=              # Supérieur ou égal
<               # Strictement inférieur (rarement utilisé)
>               # Strictement supérieur (rarement utilisé)
```

### Exemples
```ampl
x1^2 + x2^2 - 1.5 <= 0           # Inférieur ou égal
sum {i in 1..4} x[i]^2 = 40      # Égalité
1.5*x[2] - x[3] >= 0             # Supérieur ou égal
```

---

## Exemples Complets

### Exemple 1 : Problème simple
```ampl
param c := 100;
var x1;
var x2 >= 0, <= 10;
minimize f: c*(x2-x1^2)^2 + (1-x1)^2;
subject to const: x1^2 + x2^2 - 1.5 <= 0;
let x1 := 1.9;
let x2 := 2;
solve;
display x1;
display x2;
```

### Exemple 2 : Problème avec indices
```ampl
var x {1..4} >= 1, <= 5;

minimize obj: 
  x[1]*x[4]*(x[1] + x[2] + x[3]) + x[3];

subject to constr1: prod {i in 1..4} x[i] >= 25;
subject to constr2: sum {i in 1..4} x[i]^2 = 40;

let x[1] := 1;
let x[2] := 5;
let x[3] := 5;
let x[4] := 1;

solve;
display x;
display obj;
```

### Exemple 3 : Variables définies
```ampl
var a >= 1;
var b = 10*a;

s.t. macontrainte: b*cos(a) <= 2;
s.t. nouvelle1: b <= 40;
s.t. nouvelle2: b >= 1;

maximize monobjectif: -100*a;

solve;
display _varname, _var;
```

### Exemple 4 : Variables entières
```ampl
var a integer >= 1;
var b >= 1, <= 40;

s.t. macontrainte: b*cos(a) <= 2;

maximize monobjectif: -100*a + b;

solve;
display _varname, _var;
```

---

## Conseils et Bonnes Pratiques

1. **Nommage** : Utilisez des noms descriptifs pour les variables, paramètres et contraintes
2. **Commentaires** : Documentez votre code avec des commentaires
3. **Initialisation** : Initialisez les variables avec `let` avant de résoudre
4. **Séparation** : Utilisez le bloc `data` pour séparer les données du modèle
5. **Vérification** : Utilisez `display` pour vérifier les résultats
6. **Indices** : Utilisez des indices pour les problèmes avec plusieurs variables similaires
7. **Expressions** : Les expressions peuvent être sur plusieurs lignes pour la lisibilité

---

## Ressources Additionnelles

- Documentation officielle AMPL : https://ampl.com/resources/
- Guide de l'utilisateur AMPL : https://ampl.com/resources/the-ampl-book/

