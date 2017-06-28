This partial serves as a location for importing all fonts used in the application.

## @font-face
For all fonts of the same family and style we use the same value for font-family. This value is the same one we use as a reference in the `$font-primary` and `font-second` variables. We can use this single declaration but then change the font-weight to house multiple styles under one font. You will also notice we have multiple lines under the src: property. We do this to account for the various browsers preferences to different font extensions.