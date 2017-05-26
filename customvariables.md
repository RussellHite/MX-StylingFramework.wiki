One of the key differences between Sass and CSS is SASS's use of variables. As with any coding language Sass variable hold a value and allow items like colors, that are typically very hard to remember formatted as hexcodes, easy to remember. The _customvariables.scss file should contain only variables and no css code. This file will act as a reference point to better understand the  design system for your application.

## Colors
This makes up more than 50% of the variables. By default the variables use the Bootstrap naming convention of colors such as primary, inverse, default, etc.

*Lines 7-13 define these base variables:*
  ```$brand-default: 	                    #ECECEC;
     $brand-primary: 	                    #011F5B;
     $brand-inverse: 	                    #FA672B;
     $brand-info: 	                    #3498db;
     $brand-success: 	                    #31AF64;
     $brand-warning: 	                    #f39c12;
     $brand-danger: 	                    #c0392b;
  ```

*Lines 58 - 102 are variations on these colors*

## Fonts
Variables are used to easily reference the font family you want to use. These variables are used most heavily in the [typography partial|typography]. You see how fonts are loaded into the app in the [fonts partial|fonts]. 

*Lines 22 & 23*
  ```$font-primary: 	                        "open_sans", Helvetica, Arial, sans-serif;
$font-second:                           "open_sans_cond",  Helvetica, Arial, sans-serif;
  ```
The other main font variables are font sizes based on the h1 - h6 font tags.

## Layout Spacing

## Media Query Breakpoints

