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
When working with layout girds in your app you have probably seen large amounts of padding added around your content. Sometimes this works the way you want it too. Other times not so much. These variables are what define how large that space is with different variables used for different device types 
*Lines 125 - 138*
  ```$default-spacing-top:                   35px !default;
     $default-spacing-right:                 40px !default;
     $default-spacing-bottom:                35px !default;
     $default-spacing-left:                  40px !default;

     $m-default-spacing-top:                 10px !default;
     $m-default-spacing-right:               15px !default;
     $m-default-spacing-bottom:              10px !default;
     $m-default-spacing-left:                15px !default;

     $t-default-spacing-top:                 20px !default;
     $t-default-spacing-right:               30px !default;
     $t-default-spacing-bottom:              20px !default;
     $t-default-spacing-left:                30px !default;
  ```

## Media Query Breakpoints
Media Queries are what make the layout grid widget in the modeler work. Although the layout grid can make your app responsive pretty easily, to make all elements in your app responsive you will need to use these variables to write your own media queries.
*lines 164 - 187*
