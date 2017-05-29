
* [One to one reference](One-To-One-Relationships#one-to-one-reference)
* [One to one composition](One-To-One-Relationships#one-to-one-composition)
* [One to one aggregation](One-To-One-Relationships#one-to-one-aggregation)


## One to one reference

![Class Diagram](https://raw.github.com/mihaistoie/histria-js/master/img/employee-departament.png)

```json
{
    "type": "object",
    "name": "car",
    "nameSpace": "compositions",
    "properties": {
        "engineChangedHits": {
            "type": "integer",
            "default": 0
        },
        "engineName": {
            "type": "string"
        }
        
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
```


## One to one aggregation

