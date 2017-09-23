#Model definition JSON file

The model JSON file declaratively defines a Histria model
 
## Structure
{
   "name": "Customer",
   "primaryKey": ["id"],
   "indexes": [],
   "properties": {},
   "relations": {},
} 
## Id 

By default Histria framework adds:   

"id": {"type": "number", "generated": true}

## Primary Key

* Single field primary key "primaryKey": ["code"]
* Multiple field primary key "primaryKey": ["firstName", "lastName"]
* Not specified, uses "id" as primary key     "primaryKey": ["id"])





