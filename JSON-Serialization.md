## One to one composition
### Class Diagram
![Class Diagram](https://raw.github.com/mihaistoie/histria-js/master/img/car-engine.png)
### JSON Serialization

Pattern:
```json
{
    "properties": [
        "id",
        "name",
        { "engineId": "engineId" }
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

Pattern:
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

Pattern:
```json
{
    "properties": [
        "name",
        {
            "engine": {
                "properties": [
                    "code"
                ]

            }
        }
    ]
}
```
Result: 
```json
{
    "name": "Renault Clio III",
    "engine": {
        "code": "FDX15PIU"
    }
}

```



