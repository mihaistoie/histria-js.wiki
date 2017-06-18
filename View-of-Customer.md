* [Class Diagram](View-of-Customer#class-diagram)
* [Declaring Customer entity)](View-of-Customer#class-diagram)
* [Declaring the view of Customer](View-of-Customer#class-diagram)
* [Coding the rule that calculate "Full name"](View-of-Customer#class-diagram)

## Class diagram

![Class Diagram](https://raw.github.com/mihaistoie/histria-js/master/img/viewofcustomer.png)

## Declaring Customer entity

File `customer.json` :

```json
{
    "name": "customer",
    "type": "object",
    "nameSpace": "customer-view-sample",
    "properties": {
        "firstName": {
            "title": "First Name",
            "type": "string"
        },
        "lastName": {
            "title": "Last Name",
            "type": "string"
        }
    }
}
```
## Declaring the view of Customer

File `customer-view.json` :

```json
{
    "name": "customerView",
    "type": "object",
    "view": true,
    "nameSpace": "customer-view-sample",
    "properties": {
        "fullName": {
            "title": "FullName Name",
            "type": "string"
        }
    },
    "relations": {
        "customer": {
            "type": "hasOne",
            "model": "customer",
            "aggregationKind": "composite"
        }
    },
    "states": {
        "fullName": {
            "isReadOnly": true
        }
    }
}
```

## Coding the rule that calculate "Full name"


[Back to Declaring a view of a persistent entity](./Declaring-a-view-of-a-persistent-entity)
