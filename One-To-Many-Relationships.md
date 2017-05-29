* [One to many composition](One-To-Many-Relationships#one-to-many-composition)
* [One to many aggregation](One-To-Many-Relationships#one-to-many-aggregation)

## One To Many Composition

## One To Many Aggregation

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
