* [One to many composition](One-To-Many-Relationships#one-to-many-composition)
* [One to many aggregation](One-To-Many-Relationships#one-to-many-aggregation)

## One To Many Composition

![Class Diagram](https://raw.github.com/mihaistoie/histria-js/master/img/order-orderitem.png)

```json
{
    "type": "object",
    "name": "order",
    "nameSpace": "compositions",
    "properties": {
        "totalAmount": {
            "type": "number",
            "default": 0
        }
    },
    "relations": {
        "items": {
            "type": "hasMany",
            "model": "orderItem",
            "aggregationKind": "composite",
            "invRel": "order"
        }
    }
}

{
    "type": "object",
    "name": "orderItem",
    "nameSpace": "compositions",
    "properties": {
        "amount": {
            "type": "number",
            "default": 0
        }
    },
    "relations": {
        "order": {
            "type": "belongsTo",
            "model": "order",
            "aggregationKind": "composite",
            "invRel": "items"
        }
    }
}
```

## One To Many Aggregation

![Class Diagram](https://raw.github.com/mihaistoie/histria-js/master/img/cd-song.png)

```json
{
    "type": "object",
    "name": "cd",
    "nameSpace": "aggregations",
    "properties": {
        "duration": {
            "type": "integer",
            "default": 0
        }
    },
    "relations": {
        "songs": {
            "type": "hasMany",
            "model": "song",
            "aggregationKind": "shared",
            "invRel": "cd"
        }
    }
}

{
    "type": "object",
    "name": "song",
    "nameSpace": "aggregations",
    "properties": {
        "duration": {
            "type": "integer",
            "default": 0
        }
    },
    "relations": {
        "cd": {
            "type": "belongsTo",
            "model": "cd",
            "aggregationKind": "shared",
            "invRel": "songs"
        }
    }
}
```

[Back to Modeling Entity Relationships](./Modeling-Entity-Relationships)

