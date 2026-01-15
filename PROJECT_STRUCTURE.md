# Project Structure

```text
ecommerce-api/
├── pom.xml
└── src
    └── main
        ├── java
        │   └── com
        │       └── ecommerce
        │           └── api
        │               ├── EcommerceApiApplication.java
        │               ├── controller
        │               │   └── OrderController.java
        │               ├── dto
        │               │   ├── OrderRequest.java
        │               │   └── OrderItemRequest.java
        │               ├── model
        │               │   ├── ContactMech.java
        │               │   ├── Customer.java
        │               │   ├── OrderHeader.java
        │               │   ├── OrderItem.java
        │               │   └── Product.java
        │               ├── repository
        │               │   ├── ContactMechRepository.java
        │               │   ├── CustomerRepository.java
        │               │   ├── OrderItemRepository.java
        │               │   ├── OrderRepository.java
        │               │   └── ProductRepository.java
        │               └── service
        │                   └── OrderService.java
        └── resources
            ├── application.properties
            ├── data.sql
            └── schema.sql
```
