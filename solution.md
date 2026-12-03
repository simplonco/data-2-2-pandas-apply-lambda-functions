---
title: "2.2 Pandas - Apply & Lambda Functions - Solution"
description: "Apprends à appliquer tes propres fonctions aux colonnes et aux lignes d'un DataFrame avec apply, et à écrire des fonctions lambda."
show_toc: true
parent: "2.2 Pandas - Apply & Lambda Functions"
---

Voici une solution pour chaque mission du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-2-2-pandas-apply-lambda-functions/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code donne les mêmes colonnes, il est tout aussi valable !

```python
import pandas as pd

link = 'https://raw.githubusercontent.com/simplonco/data-2-2-pandas-apply-lambda-functions/main/data/books.csv'
books = pd.read_csv(link, nrows = 13)
print(books.shape)
# (13, 12)
```

## Mission 1

> Use `apply` to create a new column called `reviews_opinion`: `'very good'` from 4.5 to 5, `'good'` from 4 to 4.5 (excluded), `'neutral'` from 3 to 4 (excluded), `'bad'` below 3.

```python
def opinion(rating):
    if rating >= 4.5:
        return 'very good'
    elif rating >= 4:
        return 'good'
    elif rating >= 3:
        return 'neutral'
    else:
        return 'bad'

books['reviews_opinion'] = books['average_rating'].apply(opinion)
print(books['reviews_opinion'].value_counts())
# reviews_opinion
# good         8
# very good    4
# neutral      1
# Name: count, dtype: int64
```

Les conditions sont testées dans l'ordre : quand on arrive au `elif rating >= 4`, on sait déjà que la note est inférieure à 4.5. Pas besoin d'écrire les deux bornes à chaque fois.

## Mission 2

> Using `apply` with a function, create a column with the number of authors per book.

```python
def count_authors(authors):
    return len(authors.split('/'))

books['nb_authors'] = books['authors'].apply(count_authors)
print(books[['authors', 'nb_authors']].head(3))
#                       authors  nb_authors
# 0  J.K. Rowling/Mary GrandPré           2
# 1  J.K. Rowling/Mary GrandPré           2
# 2                J.K. Rowling           1
```

`split('/')` découpe le texte à chaque `/` et renvoie une liste de noms : sa longueur est le nombre d'auteurs.

## Mission 3

> Rewrite the same task as Mission 2 using a lambda function.

```python
books['nb_authors'] = books['authors'].apply(lambda authors: len(authors.split('/')))
print(books['nb_authors'].tolist())
# [2, 2, 1, 2, 2, 1, 1, 1, 1, 1, 2, 1, 1]
```

## Mission 4

> Create a column `comment_ratio` with the percentage of text reviews among the ratings: `text_reviews_count / ratings_count * 100`. Use the mathematical operations between columns.

```python
books['comment_ratio'] = books['text_reviews_count'] / books['ratings_count'] * 100
print(books['comment_ratio'].round(2).tolist())
# [1.32, 1.36, 3.85, 1.55, 0.4, 5.26, 2.86, 7.0, 1.63, 9.33, 19.98, 6.78, 3.78]
```

Les opérations entre colonnes se font ligne à ligne, sans `apply` : c'est la façon la plus simple et la plus rapide.

## Mission 5

> Obtain the same result as Mission 4 using `apply` with a function. Try both methods: apply to the whole dataset, and apply to selected columns.

Sur tout le DataFrame, la fonction reçoit une ligne complète et lit les colonnes par leur nom :

```python
def ratio_whole(row):
    return row['text_reviews_count'] / row['ratings_count'] * 100

books['comment_ratio'] = books.apply(ratio_whole, axis=1)
print(books['comment_ratio'].round(2).tolist())
# [1.32, 1.36, 3.85, 1.55, 0.4, 5.26, 2.86, 7.0, 1.63, 9.33, 19.98, 6.78, 3.78]
```

Sur les colonnes sélectionnées, la fonction reçoit une ligne qui ne contient que ces colonnes, dans l'ordre de la sélection :

```python
def ratio_selected(row):
    ratings = row.iloc[0]
    text_reviews = row.iloc[1]
    return text_reviews / ratings * 100

books['comment_ratio'] = books[['ratings_count', 'text_reviews_count']].apply(ratio_selected, axis=1)
print(books['comment_ratio'].round(2).tolist())
# [1.32, 1.36, 3.85, 1.55, 0.4, 5.26, 2.86, 7.0, 1.63, 9.33, 19.98, 6.78, 3.78]
```

Dans les deux cas, `axis=1` est indispensable : sans lui, la fonction recevrait une colonne entière au lieu d'une ligne.

## Mission 6

> Obtain the same result as Mission 5 using `apply` with a lambda function. Try both methods.

```python
# Sur tout le DataFrame
books['comment_ratio'] = books.apply(lambda row: row['text_reviews_count'] / row['ratings_count'] * 100, axis=1)

# Sur les colonnes sélectionnées
books['comment_ratio'] = books[['ratings_count', 'text_reviews_count']].apply(lambda row: row.iloc[1] / row.iloc[0] * 100, axis=1)

print(books['comment_ratio'].round(2).tolist())
# [1.32, 1.36, 3.85, 1.55, 0.4, 5.26, 2.86, 7.0, 1.63, 9.33, 19.98, 6.78, 3.78]
```

## Mission 7

> Extract the year from the `publication_date` column. How many years of publication are recorded in this dataset? Which are they?

```python
books['year'] = books['publication_date'].apply(lambda date: int(date.split('/')[2]))

print(books['year'].nunique())
# 6
print(sorted(books['year'].unique().tolist()))
# [1996, 2002, 2003, 2004, 2005, 2006]
```

Les dates sont au format américain mois/jour/année (`9/16/2006`) : l'année est le troisième morceau après un `split('/')`. On peut aussi convertir la colonne en dates, comme dans la ressource 1.4, puis lire l'année avec `.dt.year` :

```python
years = pd.to_datetime(books['publication_date'], format='%m/%d/%Y').dt.year
print(sorted(years.unique().tolist()))
# [1996, 2002, 2003, 2004, 2005, 2006]
```

Sur ces 13 livres, il y a donc **6 années** de publication : 1996, 2002, 2003, 2004, 2005 et 2006.
