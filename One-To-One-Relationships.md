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
            "aggregationKind": "none",
            "model": "department",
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
            "type": "hasOne",
            "model": "department"
            //"localFields": ["departmentId"],
            //"foreignFields": ["id"],
            //"aggregationKind": "none"
        }
    }
}
```

