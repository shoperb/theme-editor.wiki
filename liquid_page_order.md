# Orders collection
Has the same methods as [Default Collection](liquid_page_default_collection).


# Order attributes

* name
* number
* token - unique token of an order
* email
* total
* subtotal
* total_shipping
* total_taxes
* requires_shipping?
* requires_taxation?
* created_at
* state
* notes - notes are left to order
* [shipping_method](liquid_page_shipping_method)
* [payment_method](liquid_page_payment_method)
* payment_method_name - name of payment method
* [billing_address](liquid_page_address)
* shipping_address? - if we have shipping address
* [shipping](liquid_page_address)
* [items](liquid_page_order_items)
* [customer](liquid_page_customer)
* [currency](liquid_page_currency)
* url - produces url to order
* payment_url - produces url to make payment
