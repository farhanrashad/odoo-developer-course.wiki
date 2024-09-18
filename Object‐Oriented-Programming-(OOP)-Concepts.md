### **Lecture on Object-Oriented Programming (OOP) Concepts in Odoo 17**

In this lecture, we will explore the fundamentals of Object-Oriented Programming (OOP) as applied within the Odoo framework. Understanding OOP principles is crucial for developing modular and maintainable code in Odoo.

---

### **1. Introduction to Object-Oriented Programming (OOP)**

OOP is a programming paradigm based on the concept of "objects," which are instances of classes. Odoo leverages OOP principles to structure its modules, models, and fields.

#### **1.1. Key OOP Concepts**

- **Classes:** Blueprints for creating objects. They define attributes and methods.
- **Objects:** Instances of classes containing data and behavior.
- **Inheritance:** Mechanism to create a new class using properties and methods of an existing class.
- **Encapsulation:** Bundling data and methods that operate on the data within one unit (class).
- **Polymorphism:** Ability for different classes to be treated as instances of the same class through a common interface.

---

### **2. Classes and Objects in Odoo**

In Odoo, models are implemented as Python classes, and each model represents a database table.

#### **2.1. Defining a Model (Class)**

A model in Odoo is defined using the `models.Model` class. Each model class maps to a table in the Odoo database.

**Example:**

```python
from odoo import models, fields

class ResPartner(models.Model):
    _name = 'res.partner'
    _description = 'Partner'

    name = fields.Char(string='Name')
    email = fields.Char(string='Email')
    phone = fields.Char(string='Phone')
```

In this example, `ResPartner` is a model class representing the `res.partner` table with three fields: `name`, `email`, and `phone`.

#### **2.2. Creating Objects**

Objects are instances of the model class. Odoo's ORM handles the creation and manipulation of these objects.

**Example:**

```python
# Create a new partner record
partner = self.env['res.partner'].create({
    'name': 'John Doe',
    'email': 'john.doe@example.com',
    'phone': '123456789'
})
```

Here, we create a new `res.partner` record with the specified values.

---

### **3. Inheritance in Odoo**

Inheritance allows for extending or modifying existing models.

#### **3.1. Extending a Model**

Odoo supports both single and multiple inheritance. You can extend a model to add new fields or methods.

**Example:**

```python
class ResPartnerExtended(models.Model):
    _inherit = 'res.partner'

    birthday = fields.Date(string='Birthday')
```

Here, `ResPartnerExtended` extends the `res.partner` model to include a new `birthday` field.

#### **3.2. Creating a New Model with Inheritance**

You can also inherit from multiple models to combine their functionality.

**Example:**

```python
class SaleOrderExtended(models.Model):
    _inherit = ['sale.order', 'account.move']

    custom_field = fields.Char(string='Custom Field')
```

This example demonstrates how `SaleOrderExtended` inherits from both `sale.order` and `account.move`.

---

### **4. Encapsulation in Odoo**

Encapsulation refers to bundling data (fields) and methods within a class to protect data integrity.

#### **4.1. Private and Public Fields**

Odoo follows a convention where fields prefixed with an underscore `_` are considered private. These fields should not be accessed directly from outside the class.

**Example:**

```python
class ProductTemplate(models.Model):
    _inherit = 'product.template'

    _private_field = fields.Char(string='Private Field')
    public_field = fields.Char(string='Public Field')
    
    def _private_method(self):
        # Method not intended for external use
        pass

    def public_method(self):
        # Public method
        return self._private_method()
```

Here, `_private_field` and `_private_method` are internal, while `public_field` and `public_method` are meant for external use.

#### **4.2. Method Access**

Methods can be defined as public or protected. Public methods are accessible from outside the class, while protected methods are intended for internal use.

**Example:**

```python
class SaleOrder(models.Model):
    _inherit = 'sale.order'

    def _compute_discount(self):
        # Internal method to compute discount
        pass

    def apply_discount(self):
        self._compute_discount()
        # Public method to apply discount
```

---

### **5. Polymorphism in Odoo**

Polymorphism allows different classes to be treated as instances of the same class through a common interface.

#### **5.1. Method Overriding**

In Odoo, you can override methods from parent classes to change or extend their behavior.

**Example:**

```python
class SaleOrder(models.Model):
    _inherit = 'sale.order'

    def action_confirm(self):
        # Overriding the confirm action to include custom logic
        super(SaleOrder, self).action_confirm()
        # Custom logic here
```

Here, the `action_confirm` method from `sale.order` is extended with additional behavior.

#### **5.2. Using Inheritance for Polymorphism**

When you inherit from multiple models, you can use polymorphism to interact with objects in a unified manner.

**Example:**

```python
class CustomModel(models.Model):
    _inherit = 'base.model'

    def process(self):
        # Process method that behaves differently based on the model
        if self._name == 'model.a':
            self.method_a()
        elif self._name == 'model.b':
            self.method_b()
```

In this example, the `process` method adapts its behavior based on the actual model.

---

### **6. Practical Examples**

#### **6.1. Customizing the CRM Module**

Create a new model to extend the CRM module with additional functionality.

**Example:**

```python
class CrmLeadExtended(models.Model):
    _inherit = 'crm.lead'

    lead_source = fields.Char(string='Lead Source')

    def action_set_partner(self):
        # Custom method to set a partner
        pass
```

#### **6.2. Adding Functionality to the Inventory Module**

Extend the inventory module to include a new field and method.

**Example:**

```python
class StockPickingExtended(models.Model):
    _inherit = 'stock.picking'

    custom_field = fields.Char(string='Custom Field')

    def custom_method(self):
        # Custom logic for stock picking
        pass
```

---

### **7. Best Practices**

- **Design Classes with Single Responsibility:** Ensure each class has a specific purpose and responsibility.
- **Encapsulate Data and Methods:** Use private fields and methods to maintain class integrity.
- **Use Inheritance Wisely:** Extend models when necessary but avoid excessive or unnecessary inheritance.
- **Document Your Code:** Provide clear comments and documentation for custom methods and fields.

---

### **8. Conclusion**

Understanding and applying OOP concepts in Odoo allows you to build modular, maintainable, and scalable applications. By leveraging classes, inheritance, encapsulation, and polymorphism, you can create efficient and robust Odoo modules.

---

### **9. Exercises:**

1. **Create a New Model:** Define a new model with fields and methods, ensuring encapsulation and proper use of inheritance.
2. **Extend an Existing Model:** Extend an existing Odoo model to add new functionality and override a method.
3. **Apply Polymorphism:** Implement a method that behaves differently based on the model or class type.

Practicing these exercises will reinforce your understanding of OOP principles and their application in Odoo development.