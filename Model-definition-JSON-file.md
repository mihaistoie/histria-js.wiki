The model JSON file declaratively defines a Histria model.
 
## Structure of model definition JSON file
```javascript
{
   "name": "Customer",
   "title": "A Customer model ..."
   "nameSpace": "crm"
   "primaryKey": [...],
   "indexes": [...],
   "properties": { ...},
   "relations": { ... },
   "methods": { ... },
   "states": { ... }
} 
```
## Name
The name of the model.

## Namespace
Used to organize models by feature.

## Primary Key
Uniquely identifies an instance of model.
Default value : `["id"]`

* Single field primary key `"primaryKey": ["code"]`
* Multiple field primary key `"primaryKey": ["firstName", "lastName"]` 

## Indexes

## Properties
The properties key defines one or more  properties.

```json
{
    "name": "Customer",
    "nameSpace": "crm",
    "primaryKey": ["id"],
    "properties": {
        "id": {
            "type": "integer",
            "generated": true,
            "format": "id"
        },
        "firstName": {
            "type": "string",
            "title": "First Name"
        },
        "lastName": {
            "type": "string",
            "title": "Last Name"
        }
 
    }
 } 
```
By default Histria adds `"id": {"type": "number", "generated": true}`.

| Type  | Format | Description |
| ------------- | ------------- |------------- |
| integer  |   |  Integer 32 bit|
| integer  | id  |  Integer 64 bit|
| integer  | int64  |  Integer 64 bit|
| integer  | int16  |  SmallInt|
| number  | money  | Currency|
| number  |   | use precision, decimals to DECIMAL(precision, decimals) |
| string  |   | Default maxLength = 256 |
| string  | code  | String used for codes, Default maxLength = 32 |
| string  | memo  | Long string Default maxLength = 2000/4000  |
| string  | date  | Date|
| string  | date-time  | Date Time|
| string  | stream  | BLOB property|

## Relations
The `relations` key defines relationships between models through a JSON object. See [Modeling Model Relationships](./Modeling-Model-Relationships) for details.


## Methods

## States


   







