The model JSON file declaratively defines a Histria model.
 
## Structure of model definition JSON file
```javascript
{
   "name": "Customer",
   "title": "A Customer model ..."
   "nameSpace": ""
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

## Relations

## Properties

## Methods

## States


By default Histria framework adds:   

"id": {"type": "number", "generated": true}





