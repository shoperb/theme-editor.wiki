RTE can show order info but orders are not synced. To have order info for development purpose data/orders.yml

Relations:
* bill_address_id -> addresses.yml ID
* ship_address_id -> addresses.yml ID
* ship_method_id -> shipping_methods.yml ID

To add items to order: order_items.yml with order_id: X pointing to order ID