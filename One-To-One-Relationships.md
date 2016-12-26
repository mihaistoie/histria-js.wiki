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
            "multiplicity": "one"
            //"localFields": ["departmentId"],
            //"foreignFields": ["id"]

        }
    }
}
```

