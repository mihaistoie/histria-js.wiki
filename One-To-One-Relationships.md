* One to one composition
* One to one reference

Reference by code
```javascript
 {
    "type": "object",
    "name": "employee",    
    "properties": { },    
    "relations": {
        "department": {
            "title": "Department",
            "type": "hasOne",
            "model": "department",
            "multiplicity": "one",
            "localFields": ["departmentCode"],
            "foreignFields": ["code"]
        }
    }
}

```

Reference by id

```javascript
{
    "type": "object",
    "name": "employee",    
    "properties": { },    
    "relations": {
        "department": {
            "title": "Department",
            "type": "association",
            "model": "department",
            "multiplicity": "hasOne"
            //"localFields": ["departmentId"],
            //"foreignFields": ["id"]

        }
    }
}
```

