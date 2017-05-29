* One to one reference

![Class Diagram](https://raw.github.com/mihaistoie/histria-js/blob/master/img/employee-departament.png|alt=octocat)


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

