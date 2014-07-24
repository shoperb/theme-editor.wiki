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