Generating random colors with a good distribution is a harder problem than it appears on the surface. Color space is a subjective non-uniform multi-dimensional space. In other words, we perceive the similarity of colors independently of any obvious non-subjective physical metric such as wavelength. The mathematics of color perception are explained very well [in this article by Bruce MacEvoy](https://www.handprint.com/HP/WCL/color2.html). 

The simplest solution for small sets of distinct random colors is to use a curated list such as [Sasha Trubetskoy's list of 20 Colors](https://sashamaps.net/docs/resources/20-colors/) or [Kelly's list of 22 colors of Maximum Contrast](http://artshacker.com/wp-content/uploads/2014/12/Kellys-22-colour-chart.jpg).

For some industries, like architecture and construction, predefined color lists exist such as [the BIM Technical Standards: MEP Color Mapping](https://www.gsa.gov/real-estate/design-construction/3d4d-building-information-modeling/guidelines-for-bim-software/guidelines/technical-standards/bim-technical-standards-mep-color-mapping) or [Standard Land Uses in Maps](https://www.austintexas.gov/sites/default/files/files/Planning/zoning_landuse_chart.pdf).

A closely related problem is the task of sorting colors which is covered very well by [this article by Alan Zuconni](https://www.alanzucconi.com/2015/09/30/colour-sorting/).

One of the most important lessons in this space is that different color representations, that correspond to different colors spaces. Some of the most common color spaces to get you started

* [RGB](https://en.wikipedia.org/wiki/RGB_color_spaces)
* [HSL and HSV](https://en.wikipedia.org/wiki/HSL_and_HSV) - included together because they are very closely related 
* [CIELUV](https://en.wikipedia.org/wiki/CIELUV)
* [CIELAB](https://en.wikipedia.org/wiki/CIELAB_color_space)

Mapping between color spaces is often presented rather naively, and many incorrect and incomplete algorithms abound. The [Colourful C# Library](https://github.com/tompazourek/Colourful) by [Tom Pažourek](https://github.com/tompazourek) explores the subject of [color space conversion in depth](https://github.com/tompazourek/Colourful/blob/master/docs/topic-conversion.md) and shares insights as to the [importance of illuminants during conversion](https://github.com/tompazourek/Colourful/blob/master/docs/topic-illuminants.md).

Stack Overflow Question on Generating Colors
* https://stackoverflow.com/questions/470690/how-to-automatically-generate-n-distinct-colors
* https://stackoverflow.com/questions/1168260/algorithm-for-generating-unique-colors
* https://stackoverflow.com/questions/773226/generate-unique-colours
* https://stackoverflow.com/questions/309149/generate-distinctly-different-rgb-colors-in-graphs

Stack Overflow Question on Converting Colors
* https://stackoverflow.com/questions/3018313/algorithm-to-convert-rgb-to-hsv-and-hsv-to-rgb-in-range-0-255-for-both
* https://stackoverflow.com/questions/24852345/hsv-to-rgb-color-conversion
* https://stackoverflow.com/questions/2353211/hsl-to-rgb-color-conversion
* https://stackoverflow.com/questions/3597417/php-hsv-to-rgb-formula-comprehension
* https://stackoverflow.com/questions/28058277/android-convert-from-rgb-to-hsv-and-viceversa
* https://stackoverflow.com/questions/359612/how-to-convert-rgb-color-to-hsv

More Articles:
* https://www.vis4.net/blog/2011/12/avoid-equidistant-hsv-colors/

Color Space Conversion Libraries
* https://github.com/mattrobenolt/colors.py
* https://github.com/gka/chroma.js
* https://github.com/jrus/chromatist
* https://github.com/xav/Grapefruit
* https://github.com/tompazourek/Colourful

Online Tools
* https://medialab.github.io/iwanthue/
* https://colorbrewer2.org/# 
* https://color.adobe.com/create/color-wheel
* https://www.canva.com/colors/color-wheel/
* https://coolors.co/