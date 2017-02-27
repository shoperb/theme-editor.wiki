# Products collection
Has the same methods as [Default Collection](liquid_page_default_collection).
In addition to default collection search methods it can be sorted by:
* products.order_by_created_asc
* products.order_by_created_desc
* products.order_by_updated_asc
* products.order_by_updated_desc
* products.order_by_name_asc
* products.order_by_name_desc
* products.order_by_price_asc
* products.order_by_price_desc
Or call smth like products['order_by_price_asc'].

# Product attributes
* id 
* name
* handle - product slug
* url - url to get product
* max_price - max price calculated by max price of the variant
* min_price - min price calculated by min price of the variant
* pice - is min price
* min_discount_price - the smallest discounted price of the variant
* max_discount_price
* min_active_price - if discount is active, returns discounted price, otherwise usual price
* max_active_price
* available? - if product is available (checks stock and if we need to check it)
* description
* options - product_attributes
* [category](liquid_page_category)
* [vendor](liquid_page_vendor)
* [type](liquid_page_product_type) - gives product type model
* [variants](liquid_page_variant) - collection of variants
* [available_variants](liquid_page_variant) - collection of only available variants
* [image](liquid_page_image) - primary product image
* [images](liquid_page_image) - collection of product images
* [attributes](liquid_page_product_attribute) - collection af appributes
* [variant_properties](liquid_page_variant_property) - collection of Variant Properties
* [others_in_category](liquid_page_products) - collection of products whicha are in the same category