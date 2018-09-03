# Variant attributes
* id 
* name
* price (the original price of variant, how store owner specified it)
* discount price (price with discount if discount exists. Otherwise: nil)
* discount? (whether discount exists)
* discount_period? (whether discount has a period of time specified)
* discount_start (start date of discount)
* discount_end (end date of discount)
* current_price (price, which should actually take place for end-user. If any discount exists, it already contains a discount)
* compare_at (market price)
* available?
* sku
* stock
* weight
* width
* height
* depth
* digital
* url
* options (collection of values of variant attributes)
* [image](liquid_page_image) - primary variant image
* [images](liquid_page_image) - collection of variant images
* [attributes](liquid_page_product_attribute) - collection of variant attributes
* json
* cached_json
