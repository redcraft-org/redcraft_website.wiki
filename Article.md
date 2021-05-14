# Article architecture in database

## Database

### Conceptual schema
![Conceptual schema](https://user-images.githubusercontent.com/32349475/118190723-6d9ce100-b43b-11eb-83fd-891472503c83.png)

### Constraint
- Article: (id_article, #language_id), unique.
- LocalizedCategory: (#category_id, #language_id), unique.
- Category: code, unique.
- Language: short_name, unique.

## API

### _Get article list_
- Route: `https://redcraft.org/api/v1/articles`
- Method: GET

#### Query parametres
- current_page:
    - integer >= 0
    - optional
- per_page:
    - integer [1, 100]
    - optional

#### Response samples:
```json
{
    "nb_page": 4,
    "current_page": 0,
    "nb_article": 89,
    "list": [
        {
            "id": 89,
            "title": "A good test",
            "overview": "Look my good test",
            "path_img": "public/test/test.png",
            "_link": {
                "article": "https://redcraft.org/api/v1/article/89/fr/a-good-test",
            }
        },
        ...
    ],
    "_link": {
        "next_page": "https://redcraft.org/api/v1/articles?page=1&per_page=15",
        "prev_page": "false"
    },
}
```

***

### _Get last articles_
- Route : `https://redcraft.org/api/v1/articles/last`
- Method: GET

#### Query parametres
- nb:
    - integer [1, 15]
    - optional

#### Response samples:
```json
{
    "list": [
        {
            "id": 89,
            "title": "A good test",
            "overview": "Look my good test",
            "path_img": "public/test/test.png",
            "_link": {
                "article": "https://redcraft.org/api/v1/article/89/fr/a-good-test",
            }
        },
        ...
    ]
}
```
