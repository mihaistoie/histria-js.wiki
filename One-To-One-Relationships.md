* One to one composition
* One to one reference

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
            "multiplicity": "one",
            "localFields": [
                "departmentCode"
            ],
            "foreignFields": [
                "code"
            ]
        }
    }
}

```