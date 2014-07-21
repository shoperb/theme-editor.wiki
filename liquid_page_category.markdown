# Categories collection
In addiotion to [Default Collection](liquid_page_default_collection) methos has next ones:
* [roots](liquid_page_category) - collection of root elements

# Category
* id
* name
* handle
* [parent](liquid_page_category) - parent category
* level - shows how deep you are
* url
* [root](liquid_page_category) - returns root category element
* root?
* current?
* open?
* resccends_from (other)
* [parents](liquid_page_category) - collection of categories
* [children](liquid_page_category) - collection_of categories
* children?
* [products](liquid_page_products) - collection of this category products
* [products_with_children](liquid_page_products) - collection of products from this category and category childrens