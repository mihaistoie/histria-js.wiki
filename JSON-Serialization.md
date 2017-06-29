* [One to one composition](#one-to-one-composition)
* [One to many composition](#one-to-many-composition)
* [One to one reference](#one-to-one-reference)
* [Complex case: Tree Relationship](#complex-case-tree-relationship)

## One to one composition
### Class Diagram
![Class Diagram](https://raw.github.com/mihaistoie/histria-js/master/img/car-engine.png)
### Data

```json
{
    "id": 100,
    "name": "Renault Clio III",
    "engine": {
        "id": 255,
        "carId": 100,
        "code": "FDX15PIU"
    } 
}
```

### JSON Serialization

Pattern (for engine):
```json
{
    "properties": [
        "id",
        "name",
        { "engineId": "engine.id" }
        { "engineCode": "engine.code" }
    ]
}
```
Result: 
```json
{
    "id": 100,
    "name": "Renault Clio III",
    "engineId": 255,
    "engineCode": "FDX15PIU"
}
```

***

Pattern (for engine):
```json
{
    "properties": [
        "name",
        "engine.code"
    ]
}
```
Result: 
```json
{
    "name": "Renault Clio III",
    "code": "FDX15PIU"
}

```

***

Pattern (for engine):
```json
{
    "properties": [
        "name",
        {
            "engineInfo": "engine",
            "properties": [
                "id",
                "code"
            ]
        }
    ]
}
```
Result: 
```json
{
    "name": "Renault Clio III",
    "engineInfo": {
        "id": 255,
        "code": "FDX15PIU"
    }
}

```


***

Pattern (for engine):
```json
{
    "properties": [
        "name",
        {
            "engine": "engine",
            "$ref": "#/definitions/engine"
        }
    ],
    "definitions" : {
        "engine": {
            "properties": [
                "id",
                "code"
            ]
        }
    }
}
```
Result: 
```json
{
    "name": "Renault Clio III",
    "engine": {
        "id": 255,
        "code": "FDX15PIU"
    }
}
```
***

## One to many composition

### Class Diagram
![Class Diagram](https://raw.github.com/mihaistoie/histria-js/master/img/customer-addresses.png)
### Data
```json
{
    "id": 111,
    "fullName": "John DOE",
    "customerId": 300,
    "customer": {
        "id": 300,
        "firstName": "John",
        "lastName": "DOE",
        "adresses": [
            { "id": 1, "country": "France", "city": "Paris", "street": "Avenue des Champs-Élysées", "customerId": 300 },
            { "id": 2, "country": "USA", "city": "New York", "street": "South Sherman", "customerId": 300 }
        ]
    }
}
```
### JSON Serialization

Pattern (for ViewOfCustomer):
```json
{
    "properties": [
        "fullName",
        "customer.firstName",
        "customer.lastName",
        {
            "addresses": "customer.addresses",
            "$ref": "#/definitions/address"
        }
    ],
    "definitions": {
        "address": {
            "properties": [
                "country",
                "city"
            ]
        }
    }
}
```

Result: 
```json
{
    "fullName": "John DOE",
    "firstName": "John",
    "lastName": "DOE",
    "adresses": [
        { "country": "France", "city": "Paris" },
        { "country": "USA", "city": "New York" }
    ]
}
```
***

## One to one reference

### Class Diagram
![Class Diagram](https://raw.github.com/mihaistoie/histria-js/master/img/employee-departament.png)
### Data

Employee

```json
{
    "id": 100,
    "firstName": "Mihai",
    "lastName": "STOIE",
    "departementId": 50
   
}
```

Department

```json
{
    "id": 50,
    "title": "Research and development",
    "code": "R&D"  
}
```


### JSON Serialization

Pattern for Employee: 
```json
{
    "properties": [
        "fullName",
        "lastName",
        "departmentId",
        { "departmentCode": "department.code" },
        { "departmentTitle": "department.title" }
    ]
}
```

Result: 
```json
{
    "firstName": "Mihai",
    "lastName": "STOIE",
    "departmentId": 50,
    "departmentTitle": "Research and development",
    "departmentCode": "R&D"  
}
```
***
Pattern for Employee: 
```json
{
    "properties": [
        "fullName",
        "lastName",
        "departmentId",
        { 
            "department": "department", 
            "properties": [
                "code",
                "title"
            ]
        }
    ]
}

```

Result: 
```json
{
    "firstName": "Mihai",
    "lastName": "STOIE",
    "departmentId": 50,
    "department": {
        "title": "Research and development",
        "code":"R&D",
    }
}
```
***

## Complex case: Tree Relationship

### Class Diagram
![Class Diagram](https://raw.github.com/mihaistoie/histria-js/master/img/tree.png)
### Data

```json
{
    "id": 1,
    "name": "USA",
    "leafs": [
        {
            "id": 2,
            "parentId": 1,
            "name": "California",
            "leafs": [
                { "id": 4, "name": "San Francisco", "parentId": 2 },
                { "id": 5, "name": "Los Angeles", "parentId": 2 }
            ]
        },
        {
            "id": 6,
            "parentId": 1,
            "name": "Illinois",
            "leafs": [
                { "id": 7, "name": "Chicago", "parentId": 6 },
            ]
        }

    ]

}
```

### JSON Serialization

Pattern for Tree: 
```json
{
    "properties": [
        "name",
        {
            "leafs": "leafs",
            "$ref": "#/definitions/tree"
        }
    ],
    "definitions": {
        "tree": {
            "properties": [
                "name",
                {
                    "leafs": "leafs",
                    "$ref": "#/definitions/tree"
                }
            ]
        }
    }
}
```

Result: 
```json
{
    "name": "USA",
    "leafs": [
        {
            "name": "California",
            "leafs": [
                { "name": "San Francisco" },
                { "name": "Los Angeles" }
            ]
        },
        {
            "name": "Illinois",
            "leafs": [
                { "name": "Chicago" },
            ]
        }

    ]
}
```
***
Pattern for Tree: 
```json
{
    "allOf": [
        {  "$ref": "#/definitions/tree" }
    ],
    "definitions": {
        "tree": {
            "properties": [
                "name",
                {
                    "leafs": "leafs",
                    "$ref": "#/definitions/tree"
                }
            ]
        }
    }
}
```

Result: 
```json
{
    "name": "USA",
    "leafs": [
        {
            "name": "California",
            "leafs": [
                { "name": "San Francisco" },
                { "name": "Los Angeles" }
            ]
        },
        {
            "name": "Illinois",
            "leafs": [
                { "name": "Chicago" },
            ]
        }

    ]
}
```
***

