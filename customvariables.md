One of the key differences between Sass and CSS is SASS's use of variables. As with any coding language Sass variable hold a value and allow items like colors, that are typically very hard to remember formatted as hexcodes, easy to remember. The _customvariables.scss file should contain only variables and no css code. This file will act as a reference point to better understand the  design system for your application.

## Colors
This makes up more than 50% of the variables. By default the variables use the Bootstrap naming convention of colors such as primary, inverse, default, etc.

Lines 7-13 define these base variables:
  ```$brand-default: 	                    #ECECEC;
   $brand-primary: 	                    #011F5B;
     $brand-inverse: 	                    #FA672B;
     $brand-info: 	                    #3498db;
     $brand-success: 	                    #31AF64;
     $brand-warning: 	                    #f39c12;
     $brand-danger: 	                    #c0392b;```