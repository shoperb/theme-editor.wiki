Templates can be built using liquid templating language.  
!!NB!! Set templates list

Default variables on each page:
* [errors](liquid_page_errors) (collection)
* [meta](liquid_page_meta) (if persist)
* [categories](liquid_page_category) (collection)
* [collections](liquid_page_collections) (collection)
* [cart](liquid_page_cart) (shopping cart)
* [menus](liquid_page_menus) (collection)
* [pages](liquid_page_pages) (collection)
* [products](liquid_product_pages) (collection)
* [blog_posts](liquid_page_blog_post) (collection)
* [countries](liquid_page_country) (collection)
* [search](liquid_page_search) (search result)
* [shop](liquid_page_shop) (shop configuration)
* current_page - current page id. Integer
* path - page path
* params - parameters which were sent to server. Hash
* get_params - clean parameters which you got through GET request. No additional information. Data type: Hash
* template - action_name. Usually it is 'show'
* template_name - rendered template name
* [url](liquid_page_url) (object with the site possible urls)
* [form_actions](liquid_page_form_actions) (object with the form possible urls to post data)
* [settings](liquid_page_settings) (shop theme settings)