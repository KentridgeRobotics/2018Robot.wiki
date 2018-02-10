Current Color: (128, 255, 0)

(Hue, Saturation, Luminosity) all between 0 and 255

Hue: is it red, blue, purple, etc.

Saturation: how much of the color is there? How far away is it from grey?

Luminosity: How bright is it?

128,255,0

String networkValue = "" + 128 + "," + 255 + "," + 0;
----

String[] networkParts = networkValue.split(",");

String hueString = networkParts[0];
String saturationString = networkParts[1];
String luminanceString = networkParts[2];

int hue = Integer.parseInt(hueString);
int saturation = Integer.parseInt(saturationString);
int luminance = Integer.parseInt(luminanceString);




