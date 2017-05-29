
* [One to one reference](One-To-One-Relationships#one-to-one-reference)
* [One to one composition](One-To-One-Relationships#one-to-one-composition)
* [One to one aggregation](One-To-One-Relationships#one-to-one-aggregation)


## One to one reference

![Class Diagram](https://raw.github.com/mihaistoie/histria-js/master/img/employee-departament.png)

```json
{
    "type": "object",
    "name": "employee",    
    "properties": { },    
    "relations": {
        "department": {
            "title": "Department",
            "type": "hasOne",
            "model": "department",
            "aggregationKind": "none"
        }
    }
}
```

## One to one composition

![Class Diagram](https://raw.github.com/mihaistoie/histria-js/master/img/car-engine.png)


```json
{
    "type": "object",
    "name": "car",
    "nameSpace": "compositions",
    "properties": {
    },
    "relations": {
        "engine": {
            "type": "hasOne",
            "model": "engine",
            "aggregationKind": "composite",
            "invRel": "car"
        }
    }
}

{
    "type": "object",
    "name": "engine",
    "nameSpace": "compositions",
    "properties": {
        "name": {
            "type": "string"
        }
    },
    "relations": {
        "car": {
            "type": "belongsTo",
            "model": "car",
            "aggregationKind": "composite",
            "invRel": "engine"
        }
    }
}
```


## One to one aggregation

![Class Diagram](https://raw.github.com/mihaistoie/histria-js/master/img/car-driver.png)

```json
{
    "type": "object",
    "name": "car",
    "nameSpace": "aggregations",
    "properties": {
    },
    "relations": {
        "drivenBy": {
            "type": "hasOne",
            "model": "driver",
            "aggregationKind": "shared",
            "invRel": "drives"
        }
    }
}

{
    "type": "object",
    "name": "driver",
    "properties": {
    },
    "nameSpace": "aggregations",
    "relations": {
        "drives": {
            "type": "belongsTo",
            "model": "car",
            "aggregationKind": "shared",
            "invRel": "drivenBy"
        }
    }
}

```

[Back to Modeling Entity Relationships](./Modeling-Entity-Relationships)
