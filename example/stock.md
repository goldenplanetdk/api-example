To add stock presentation in physical warehouses there are Places/Warehouse - /api/v3/places.json
Using places there is possibility to specify stock information in each place per article/variant

send PUT request to variant PUT /api/v3/products/1/variants/1001.json

```json
{
      "place_stocks": [
        {
          "place": 1,
          "local_quantity": 2,
          "low_stock_level": 3,
          "stock_location": {
            "building": "B1"
          },
          "recommended_order_qty": 100
        }
      ]
}
```

A variant has at most one stock entry per place. Entries for places the variant already has are updated, and entries for new places are added. If a request names the same place twice, only the last entry is used.

Also you can submit relative quantity changes, .e.g.
PUT /api/v3/products/1/variants/1001.json

```json
{
      "quantity_diff": -2
}
```
