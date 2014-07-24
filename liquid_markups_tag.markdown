# Tag markups
## Assign
```
{% assign variable_name = variable_meaning %}
```
Example:
```
{% assign product_collection = menus['hidden-pages'].links['front-page-products'].object %}
```
Can be also used with outputs
```
{% assign current = forloop.index0 | modulo: 3  %}
```



## Include
Variables can be also set
```
{% include "partial_name" %}, partial filename is _partial_name.liquid
```
Example:
```
{% include "crumbs" %}, partial filename _crumbs.liquid
```



## Iteration
```
{% for product in product_collection.products %}
  What you are doing with product, i.e. 
  {% include 'list_product' %}
{% endfor %}
```


## Pagination
```
{% paginate your_collection by results_on_page %}
Here you have an variable {{ paginate.collection }} which is result for current page.
{% endpaginate %}
```
Inside pagination you also have [paginator object](liquid_page_paginator).


Example:
```
{% paginate collection.products.order_by_name_asc by 9 %}
  {% for product in paginate.collection %}
    {% assign current = forloop.index0 | modulo: 3  %}
    {% if current == 0 %}
      Smth
    {% endif %}
    {% include 'list_product' %}
    {% if current == 2 %} Second smth {% endif %}
  {% endfor %}
  {{ paginate | default_pagination: 'prev:<span class="icon-left"></span>', 'next:<span class="icon-right"></span>' }}
{% endpaginate %}
```

## Contact forms
{% form 'contact' %}
your inputs to be filled
{% form %}