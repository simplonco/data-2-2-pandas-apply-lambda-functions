---
title: "2.2 Pandas - Apply & Lambda Functions"
description: "Apprends à appliquer tes propres fonctions aux colonnes et aux lignes d'un DataFrame avec apply, et à écrire des fonctions lambda."
show_toc: true
---

## Introduction

Qui aime Pandas jusqu'à présent ?

![](images/qui-aime-pandas.jpg)

Bien. Si tu as aimé jusqu'ici, tu vas adorer la suite. Maintenant commence la partie vraiment cool sur Pandas !  
Tu es prêt ?

## Contenu

Dans cette ressource, tu vas apprendre à :

- ✅ appliquer des fonctions à une Series ou à une colonne d'un DataFrame,
- ✅ appliquer des fonctions à plusieurs colonnes d'un DataFrame,
- ✅ utiliser des fonctions lambda

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "2.1 Pandas - Merge and fill Missing values"](https://simplonco.github.io/data-2-1-pandas-merge-and-fill-missing-values/)

## "Apply" une fonction

### "Apply" une fonction à une Series

Tu sais créer des fonctions avec Python. Tu vas maintenant pouvoir utiliser ces fonctions sur chacune des valeurs d'une Series ou d'un DataFrame. Considérons ce [dataset](https://raw.githubusercontent.com/simplonco/data-2-2-pandas-apply-lambda-functions/main/data/weather2019.csv) :

```python
import pandas as pd

df_weather = pd.read_csv("https://raw.githubusercontent.com/simplonco/data-2-2-pandas-apply-lambda-functions/main/data/weather2019.csv")
```

Tu peux créer une fonction pour convertir les degrés Celsius en degrés Fahrenheit. Cette fonction prend un nombre comme paramètre, et renvoie un autre nombre après l'opération :

```python
def convert_CelsToFahr(degrees):
    return (degrees*1.8 + 32)

print(convert_CelsToFahr(10))
# 50.0
```

Tu peux maintenant appliquer ta fonction à la colonne `MAX_TEMPERATURE_C`. La syntaxe consiste à appliquer la fonction à une Series (ou une colonne du DataFrame). On indique le nom de la fonction sans parenthèses et sans argument. Pourquoi ? Parce que `apply` va automatiquement passer chaque valeur de la colonne (la Series) comme argument de la fonction.

```python
df_weather['MAX_TEMPERATURE_C'].apply(convert_CelsToFahr)
```

Tu obtiens alors une nouvelle Series avec le résultat. Tu peux enregistrer le résultat dans une nouvelle colonne :

```python
df_weather['MAX_TEMPERATURE_F'] = df_weather['MAX_TEMPERATURE_C'].apply(convert_CelsToFahr)
```

Attention, il faut bien comprendre que la fonction s'applique à **chacune** des valeurs de la Series, et non à la Series dans son ensemble. Ta fonction doit donc prendre un nombre en paramètre.
{:.alert-warning}

**Documentation officielle : Apply avec Pandas**

[https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.apply.html](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.apply.html)
{:.alert-info}

### Appliquer une fonction à plusieurs colonnes d'un DataFrame

Parfois, tu n'as pas besoin d'une seule colonne, mais de plusieurs. Créons une colonne `warmer_time`. Elle enregistrera le moment de la journée où il fait le plus chaud : matin, midi ou soir.  
On aura la valeur `morning` dans les lignes où la température la plus chaude est le matin, la valeur `noon` dans les lignes où la température la plus chaude est à midi, et la valeur `evening` dans les lignes où la température la plus chaude est le soir. Pour ce faire, nous allons créer la fonction suivante :

```python
def warmer_time(morning, noon, evening):
  # Les paramètres d'entrée sont les températures du matin, de midi et du soir.

  if morning > noon and morning > evening:
    return 'morning'
  if noon > morning and noon > evening:
    return 'noon'
  if evening > noon and evening > morning:
    return 'evening'
  else:
    return 'undecided'
```

Nous devons maintenant appliquer cette fonction à 3 colonnes du DataFrame en même temps : `TEMPERATURE_MORNING_C`, `TEMPERATURE_NOON_C` et `TEMPERATURE_EVENING_C`. Nous pouvons le faire facilement, de deux manières différentes :

1. Nous pouvons sélectionner les colonnes que nous voulons dans le DataFrame et exécuter `apply` sur celles-ci.
2. Nous pouvons exécuter `apply` sur l'ensemble du DataFrame, puis sélectionner les colonnes que nous voulons dans la fonction.

Voyons la structure et l'exemple pour les deux situations.

#### 1\. Sélectionne d'abord les colonnes

```python
def function_name(one_row):
  # code dans lequel chaque colonne a une position dans la variable
  return one_value


df['new_col'] = df[['col1', 'col2', ...]].apply(function_name, axis=1)
```

Une des erreurs les plus courantes est d'oublier `axis=1`. Cela signifie que le code doit être exécuté par ligne, de sorte que chaque ligne nous donne un résultat. La valeur par défaut de Pandas est `axis=0`, ce qui signifie que le code est exécuté par colonne, de sorte que nous avons un résultat pour chaque colonne.

L'application à notre exemple est la suivante :

```python
def warmer_time(temperature):

  morning = temperature.iloc[0]
  noon = temperature.iloc[1]
  evening = temperature.iloc[2]

  if morning > noon and morning > evening:
    return 'morning'
  if noon > morning and noon > evening:
    return 'noon'
  if evening > noon and evening > morning:
    return 'evening'
  else:
    return 'undecided'


df_weather['warmer_time'] = df_weather[['TEMPERATURE_MORNING_C', 'TEMPERATURE_NOON_C', 'TEMPERATURE_EVENING_C']].apply(warmer_time, axis=1)
```

Chaque ligne arrive dans la fonction sous forme de Series. `.iloc[0]` lit sa première valeur par position : ici, la température du matin.

#### 2\. Exécuter apply sur l'ensemble des données

```python
def function_name(one_row):
  # code dans lequel chaque colonne est appelée par son nom : one_row['col_name']
  return one_value


df['new_col'] = df.apply(function_name, axis=1)
```

Encore une fois, n'oublie pas `axis=1`.

L'application à notre exemple est la suivante :

```python
def warmer_time(temperature):

  morning = temperature['TEMPERATURE_MORNING_C']
  noon = temperature['TEMPERATURE_NOON_C']
  evening = temperature['TEMPERATURE_EVENING_C']

  if morning > noon and morning > evening:
    return 'morning'
  if noon > morning and noon > evening:
    return 'noon'
  if evening > noon and evening > morning:
    return 'evening'
  else:
    return 'undecided'


df_weather['warmer_time'] = df_weather.apply(warmer_time, axis=1)
```

## Apply Lambda

Lorsque le code est plus court, il est utile de l'écrire directement à l'intérieur de la ligne du `apply`. Revenons à notre premier exemple :

```python
def convert_CelsToFahr(degrees):
    return (degrees*1.8 + 32)

df_weather['MAX_TEMPERATURE_F'] = df_weather['MAX_TEMPERATURE_C'].apply(convert_CelsToFahr)
```

Dans cet exemple, la fonction a une seule ligne de traitement. Ce serait beaucoup plus lisible si nous pouvions tout écrire à l'intérieur du `apply`, n'est-ce pas ?

En fait, nous le pouvons !

Nous pouvons utiliser les fonctions lambda !

```python
df_weather['MAX_TEMPERATURE_F'] = df_weather['MAX_TEMPERATURE_C'].apply(lambda degrees: degrees*1.8 + 32)
```

Facile, n'est-ce pas ?  
Voyons un autre exemple. Créons un message automatique pour la pluie. Il pourrait être utilisé dans une application, pour donner des informations d'une manière plus familière. Chaque ligne aura le texte "Il va y avoir {valeur} mm de pluie aujourd'hui !".

<details markdown="1">
<summary>À quoi va ressembler notre code ?</summary>

```python
df_weather['rain_message'] = df_weather['PRECIP_TOTAL_DAY_MM'].apply(lambda mm: f"Il va y avoir {mm} mm de pluie aujourd'hui !")
print(df_weather['rain_message'][0])
# Il va y avoir 0.2 mm de pluie aujourd'hui !
```

Le texte contient une apostrophe (« aujourd'hui ») : on l'entoure donc de guillemets doubles.

</details>

## Ressources

**Tuto sur Apply avec Lambda**

[https://www.w3schools.com/python/python_lambda.asp](https://www.w3schools.com/python/python_lambda.asp)
{:.alert-info}

## Challenge

Dans ce challenge, ouvre le notebook [Pandas - Apply & Lambda Functions](https://colab.research.google.com/github/simplonco/data-2-2-pandas-apply-lambda-functions/blob/main/challenge.ipynb), fais-en une copie dans ton Drive et complète-le.

Tu trouveras aussi tous les exercices du notebook ci-dessous. Les consignes sont en anglais.

Welcome to the Apply Challenge! Run this cell, then have a look at the dataset:

```python
import pandas as pd

link = 'https://raw.githubusercontent.com/simplonco/data-2-2-pandas-apply-lambda-functions/main/data/books.csv'
books = pd.read_csv(link, nrows = 13)
books.head()
```

### Mission 1

Use `apply` to create a new column called `reviews_opinion`:

- if the rating is between 4.5 and 5 (4.5 included), the `reviews_opinion` is `'very good'`;
- if the rating is between 4 and 4.5 (4 included, 4.5 excluded), the `reviews_opinion` is `'good'`;
- if the rating is between 3 and 4 (3 included, 4 excluded), the `reviews_opinion` is `'neutral'`;
- if the rating is below 3, the `reviews_opinion` is `'bad'`.

### Mission 2

Using `apply` with a function, create a column with the number of authors per book (note that in the column `authors`, the names of the authors are separated by the character `/`).

### Mission 3

Rewrite the same task as Mission 2 using a lambda function.

### Mission 4

Create a column `comment_ratio`. Use the columns `ratings_count` and `text_reviews_count` to calculate the percentage of text reviews among the ratings of each book:

```
percentage = text_reviews_count / ratings_count * 100
```

Use the mathematical operations between columns.

### Mission 5

Obtain the same result as Mission 4 using `apply` with a function. Try both methods: apply to the whole dataset, and apply to selected columns.

### Mission 6

Obtain the same result as Mission 5 using `apply` with a lambda function. Try both methods: apply to the whole dataset, and apply to selected columns.

### Mission 7

Extract the year from the `publication_date` column. How many years of publication are recorded in this dataset? Which are they?

### Critères de réussite

* Toutes les missions ont été effectuées

---

[Voir la solution](solution){:.alert-info}
