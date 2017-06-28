This partial contains all the styling for the any button or link
## Button Class
*lines 6-47 define the base styling for button*  
As with all css the goal is to style the base element, in this case a button, with the most detail and then just change a specific element or set of elements to match you needs. It is within this class you apply what a baseline button will have.

##### Link class
*lines 50-57 defines the styling for a text link*


##### Images in buttons
*lines 60-68 defines the styling for a button with an image in it*  
Typically if your using glyphicons you won't have a lot of images on your buttons. The one exception to this instance is the logo of you application is button with an image. So to change the height of your image in you button change `height:20px;` to match your design.

##### Alternative button styles
*lines 78 - 110*  
All these styles correspond with the  button rendering type drop down in the properties panel of the Modeler.

##### Transparency and size
*lines 130 - 152*  
The classes `.btn-transparent, .btn-sm, .btn-lg ` are all classes you can add on in the Modeler to either remove the background and border, make it smaller or make it larger.

