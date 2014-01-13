Template can be build using liquid templating language.  
!!NB!! Set templates list
Default variables each page has:
 * [Errors](liquid_page_errors) (collection)
 * [Meta](liquid_page_meta) (if persist)
 * [Categories](liquid_page_categories) (collection)
 * [cart](liquid_page_cart) (shopping cart)
 * [menus](liquid_page_menus) (collection)
 * [pages](liquid_page_pages) (collection)
 * [search](liquid_page_search) (search result)
 * [shop](liquid_page_shop) (shop configuration)
 * current_page - current page id
 * path - page path
 * params - parameters which were sent to server
* template - action_name. Usually it is 'show'
* template_name - rendered template name