## Work In Progress
This help file is currently being developed. 21 February, 2016  But I am currently not at the keyboard.

## Overview
A Steiner Chain, as explained [on Wikipedia](http://en.wikipedia.org/wiki/Steiner_chain), creates a series of circles, around a central circle, whose edges all touch, but do not overlap.  These circle's edges also touch, but do not overlap, a second circle which contains all of the previous circles, including the first.

This filter performs a simple version of the Steiner Chain calculation, and assumes that the outer circle has the same origin point as the inner circle, and therefore draws a ring of circles around an origin circle, all of the same size.

The contents of the inner circle are drawn from the layer upon which the filter is executed on.


!["Sample execution."](https://github.com/jazzon/GMIC-GIMP-Help-Files/blob/master/html/images/sample-annular_steiner_chain_round_tiles.png)

## The Controls
!["Picture of script option controls."](https://github.com/jazzon/GMIC-GIMP-Help-Files/blob/master/html/images/annular_steiner_chain_round_tiles.png)

This section should contain a numbered list, with one entry per control displayed by the plugin.  Each entry should be formatted according to the data it provides.  The "Entry Name" (first bold characters of any entry), should match the name of the control in question, as it is shown in the GUI.  The entries below are the proper formats, with the "entry name" in this case indicating the nature of control it should be used with.  One or more "**Tip**:" entries can be associated with any control.

1. **Dimensions pixels** -- Since the resultant layer/image is square, this value determines both the width and the height of the output.  
**Default**: 800  
**Range**: 256 - 1920

2. **Delete layer source** -- A flag indicating whether or not the original layer should be deleted upon creation of the script generated image.  
**Default**: Checked (Yes delete layer)

3. **Position x origin (%)** -- (Possibly subject to change.  I am waiting to hear from samj)  This appears to function as a zoom of the origin point, causing the sampled size of the main image to increase, thus also affecting the output material in the smaller circles.

4. **Position y origin (%)** -- This effects the Y coordinate of the origin point, and offsets it downward by a percentage of the diameter of the base sample.  
**Default**: 0.00  
**Range**: 0.00 - 100.00

5. **Dimensions (%)** -- This effects a zoom factor of the source material, with 100% (the default) being fully zoomed out, thus lower values increase the magnification.  
**Default**: -- 100.00  
**Range**: 0.00 - 100.00

6.  **Angle image contour** -- Each smaller circle is normally projected with it's orientation offset by an angle equal to the angle of it's position.  Thus the top circle will be oriented 90 degrees off of horizontal, as it appears at 90 degrees off of horizontal.  This value is subtracted from the offset.  Thus if a value of 90 is entered here, a top centre circle will have it's contents displayed as if they were horizontal, while a value of 0 will cause the standard vertical appearance in said circle.  
**Default**: 0.00  
**Range**: 0.00 - 360.00

1. **Numeric Data** -- A field of this type is one which accepts input from a slider, spin-control, or text entry; where said input is expected to be numeric.  Remember that this line, and all subsequent lines in a given control's entry (except for the last one) need to end with two blank spaces before You hit Enter/Return.  If they do not, proper vertical spacing will not occur.  
**Default**: This should show the Default value displayed by the GUI, or used by the script.  Don't forget two blank spaces at the end of the line!  
**Range**: 4 - 400 (0.1 - 1509.0)  This should represent the range of values which the script can receive for this control, and function properly.  Two forms are shown, one for floating point values, and one for integers, **one of them should be used, not both**, and the parenthesis are omitted.  Don't forget two blank spaces at the end of the line!  
**TIP**: Information which could help the end user, either in script writing, or in GUI usage of the script, involving this control/parameter should be displayed as a tip.  Each piece of specific information should have it's own tip, and should be short and succinct, without being to technical.  Don't forget two blank spaces at the end of the line **only if there are more tips to follow**!  

5. **Pick List** -- This type of entry should be used anywhere the user is prompted for a choice of "one among many".  The first part of this section should contain an overall description of what is being chosen in the selection.  The sections final characters should be  
":  " (without the quotes), to ensure proper vertical formatting. The sections which follow this one do not need to reflect the order of the choices in the display, but need to begin with the default selection, which is so indicated as shown below. :  
**Choice One** -- _The default setting._ A brief description of what this choice would mean for the user.  Do not forget to end this section with two spaces on the end of the last line.  
**Choice Two** -- A brief description of what this choice would mean for the user.  Do not forget to end this section with two spaces on the end of the last line.  
**Choice Three** -- A brief description of what this choice would mean for the user.  Do not forget to end this section with two spaces on the end of the last line.  
**etc, etc, etc** -- A brief description of what this choice would mean for the user.  Do not forget to end this section with two spaces on the end of the last line, if more lines are to follow, but not on the final line!

## Input Details
If the script itself behaves differently depending on Input modes defined in the plugin itself, this section must exist.  This section may or may not have a general introduction, depending on the script.  Individual headers, of level 3 type, should exist for behaviour being detailed.  Said sections should include the input method appropriate to what is being explained, and which output methods can be used with it.  The samples below, _Black and White Modes_ and _Color Modes_ is taken from [garagecoder's Wiremap script help page](https://github.com/dtschump/gmic-community/wiki/G'MIC-GIMP-Help:-garagecoder's-Wiremap-(gcd_wiremap)) and are here as samples.  They should be removed.
### Black and White Modes
The script processes a single layer in the "Black and White" "Output" modes.  It uses oversampling by reducing the image to a width equal to the "Segments" value, and uses the values of the pixels on this temporary layer, to define it's grid.  While it will work on any RGB layer, it is meant to function on a Pseudo Greyscale layer, where every pixel's Red Green and Blue value are the same.  These "Heightmaps" as they are often called provide the truest results.  
Valid Input/Output Settings:  
**Input**: Any except None  
**Output**: Any

### Color Modes
The script process it's grid the same way in this mode as it does in in the Black and White modes, until it comes to coloring them.  At that point it draws it's colorization data from a layer _BELOW_ the source layer in the layer stack. This second layer must be visible to be used by the plugin, and thus by the script.  
Valid Input/Output Settings:  
**Input**: Any which provide the active layer and the layer below  
**Output**: Any

##Output Details
This section is identical in form and function to the Input Details section defined above, except that it applies to Output modes of G'MIC GIMP.

## Command String
This section needs no text at all, other than the string which should be used in a plugin to access this command, and the warning shown in the sample below (4 lines total).  This command string appears in pseudo code form, similar to a C or C++ declaration.  Remember to keep the two blank spaces on the end of the warning line, and the "representing..." line, for proper vertical placement.Example:

**G'MIC-GIMP command lines may not contain any spaces except for the one right after the script name!**  
gcd_wireframe int,int,float,float,int  
**representing ...**,  
gcd_wireframe segments, depth, smoothness, distance, output

## General Help Details
The final link, to other scripts by the same author, should have the URL modified as appropriate.  All other links should remain intact as-is.  This text, and the empty line, should be removed.  Only the links below should remain.

[Glossary](https://github.com/dtschump/gmic-community/wiki/Help-Glossary)&nbsp;&nbsp;[Help Home Page](https://github.com/dtschump/gmic-community/wiki/G'MIC-GIMP---Filter-Help-FIles)  
[Script Help Sorted by Menu Name](https://github.com/dtschump/gmic-community/wiki/G'MIC-GIMP-Help-Pages:-Script-Menu-Name-List)&nbsp;&nbsp;&nbsp;[Script Help Sorted by Internal Name](https://github.com/dtschump/gmic-community/wiki/G'MIC-GIMP-Help-Pages:-Script-Internal-Name-List)  
[Script Help Sorted by Author](https://github.com/dtschump/gmic-community/wiki/G'MIC-GIMP-Help-Pages:--Authors-List)&nbsp;&nbsp;&nbsp;[Script Help for This Author's Scripts](https://github.com/dtschump/gmic-community/wiki/garagecoder's-Script-Help-Files)