* [Class Diagram](View-of-Order#class-diagram)
* [Declaring Order Entity](View-of-Order#declaring-order-entity)
* [Declaring OrderItem Entity](View-of-Order#declaring-orderitem-entity)

* [Declaring the view of Customer](View-of-Order#declaring-the-view-of-customer)
* [Coding the rule that calculate "Full name"](View-of-Order#coding-the-rule-that-calculate-full-name)
* [Json Serialization for view of Customer](View-of-Order#json-serialization-for-view-of-customer)

## Class diagram

![Class Diagram](https://raw.github.com/mihaistoie/histria-js/master/img/view-order-avanced.png)

## Declaring Order Entity

File `order.json` :

```json
{
    "type": "object",
    "name": "Order",
    "nameSpace": "view-avanced",
    "properties": {
        "totalAmount": {
            "type": "number",
            "default": 0
        }
    },
    "relations": {
        "items": {
            "type": "hasMany",
            "model": "OrderItem",
            "aggregationKind": "composite",
            "invRel": "order"
        }
    }
}
```
## Declaring OrderItem Entity

File `orderitem.json` :

```json
{
    "type": "object",
    "name": "OrderItem",
    "nameSpace": "view-avanced",
    "properties": {
        "amount": {
            "type": "number",
            "default": 0
        }
    },
    "relations": {
        "order": {
            "type": "belongsTo",
            "model": "Order",
            "aggregationKind": "composite",
            "invRel": "items"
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

```typescript
export class CustomerViewRules {
    @propChanged(CustomerView, 'customer.firstName', 'customer.lastName')
    static async customerNameChanged(viewOfCustomer: CustomerView, user: Customer, eventInfo: any): Promise<void> {
        await CustomerViewRules.updateFullName(viewOfCustomer, user)
    }
    @propChanged(CustomerView, 'customer')
    static async customerChanged(viewOfCustomer: CustomerView, eventInfo: any, newValue: Customer, oldValue: Customer): Promise<void> {
        await CustomerViewRules.updateFullName(viewOfCustomer, newValue)
    }
    @title(CustomerView, 'Calculate:  FullName = FirstName + LastName')
    static async updateFullName(viewOfCustomer: CustomerView, customer: Customer): Promise<void> {
        if (customer) {
            const fn = customer.firstName;
            const ln = customer.lastName;
            const fullName = [];
            if (fn) fullName.push(fn);
            if (ln) fullName.push(ln.toUpperCase());
            await viewOfCustomer.setFullName(fullName.join(' '));
        } else {
            await viewOfCustomer.setFullName('');
        }
    }
}

```
## Json Serialization for view of Customer

Pattern :
```json
{
    "properties": [
        "fullName",
        "customer.firstName",
        "customer.lastName"
    ]
}
```

Example of serialization: 

```typescript
let viewOfCustomer = await transaction.create<CustomerView>(CustomerView);
let customer = await transaction.create<Customer>(Customer);
await viewOfCustomer.setCustomer(customer);
await customer.setFirstName('John');
await customer.setLastName('Doe');
``` 
Serialization of `viewOfCustomer`:

```json
{
    "fullName": "John DOE",
    "firstName": "John",
    "lastName": "Doe"
}
``` 
See [Json serialization by example](./JSON-Serialization) 



[Back to Declaring a view of a persistent entity](./Declaring-a-view-of-a-persistent-entity)