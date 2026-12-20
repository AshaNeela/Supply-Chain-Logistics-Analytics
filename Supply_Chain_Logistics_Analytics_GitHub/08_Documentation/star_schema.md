# Snowflake Star Schema

```mermaid
flowchart TB
    DC[DIM_CUSTOMER] --> F[FACT_ORDER_LINE]
    DP[DIM_PRODUCT] --> F
    DS[DIM_SUPPLIER] --> F
    DW[DIM_WAREHOUSE] --> F
    DCA[DIM_CARRIER] --> F
    DD[DIM_DATE] --> F
```

## Fact table grain
`MART.FACT_ORDER_LINE` is intended to contain one row per order item.

## Measures
- ORDER_QUANTITY
- SHIPPED_QUANTITY
- CANCELLED_QUANTITY
- UNIT_PRICE
- ORDER_VALUE
- NET_ORDER_VALUE
- SHIPPING_COST
- DELIVERY_DAYS

## Shipment grain
Shipment analysis is kept separately in `ANALYTICS.VW_SHIPMENT_PERFORMANCE`, with one row per shipment. This avoids treating order-item counts as shipment counts.
