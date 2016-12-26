* One to one composition
* One to one reference

Reference by code
```application/json
 {
    "type": "object",
    "name": "employee",    
    "properties": { },    
    "relations": {
        "department": {
            "title": "Department",
            "type": "association",
            "model": "department",
            "multiplicity": "one",
            "localFields": ["departmentCode"],
            "foreignFields": ["code"]
        }
    }
}

```

Reference by id

```
{
    "type": "object",
    "name": "employee",    
    "properties": { },    
    "relations": {
        "department": {
            "title": "Department",
            "type": "association",
            "model": "department",
            "multiplicity": "one"
        }
    }
}
```

