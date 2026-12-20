# Source MySQL ER Diagram

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : included_in
    SUPPLIERS ||--o{ ORDER_ITEMS : supplies
    WAREHOUSES ||--o{ ORDER_ITEMS : fulfils
    ORDER_ITEMS ||--o{ SHIPMENTS : has
    CARRIERS ||--o{ SHIPMENTS : transports
```

The source database is an OLTP-style relational model. The `ORDER_ITEMS` table connects orders to products, suppliers and warehouses. A single order item may have multiple shipment records.
