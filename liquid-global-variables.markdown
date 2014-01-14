Taken from here:
http://ecommerce.shopify.com/c/ecommerce-design/t/liquid-variable-not-staying-assigned-in-sub-template-156607

To use global variables in liquid templates you should make a snippet (partial) e.g _variables.liquid and write your global variables in there.
Then include it in the templates you need access to those variables from. Including in the layout does not work.