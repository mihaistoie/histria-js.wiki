
* [One to one reference](One-To-One-Relationships#one-to-one-reference)
* One to one aggregation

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

