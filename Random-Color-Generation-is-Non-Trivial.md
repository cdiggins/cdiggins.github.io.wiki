
Generating random colors with a good distribution is a harder problem than it appears on the surface. Color space is a subjective non-uniform multi-dimensional space. In other words, we perceive the similarity of colors independently of any obvious non-subjective physical metric such as wavelength. The mathematics of color perception are explained very well [in this article by Bruce MacEvoy](https://www.handprint.com/HP/WCL/color2.html). 

The simplest solution for small sets of distinct random colors is to use a curated list such as [Sasha Trubetskoy's list of 20 Colors](https://sashamaps.net/docs/resources/20-colors/) or [Kelly's list of 22 colors of Maximum Contrast](http://artshacker.com/wp-content/uploads/2014/12/Kellys-22-colour-chart.jpg).

For some industries, like architecture and construction, predefined color lists exist such as [the BIM Technical Standards: MEP Color Mapping](https://www.gsa.gov/real-estate/design-construction/3d4d-building-information-modeling/guidelines-for-bim-software/guidelines/technical-standards/bim-technical-standards-mep-color-mapping) or [Standard Land Uses in Maps](https://www.austintexas.gov/sites/default/files/files/Planning/zoning_landuse_chart.pdf).

## Sorting Colors

A closely related problem is the task of sorting colors which is covered very well by [this article by Alan Zuconni](https://www.alanzucconi.com/2015/09/30/colour-sorting/). Also related is [this article by Gregor Aisch](https://www.vis4.net/blog/2011/12/avoid-equidistant-hsv-colors/). 

## Color Spaces

One of the most important lessons in this space is that different color representations, that correspond to different colors spaces. Some of the most common color spaces include:

* [RGB](https://en.wikipedia.org/wiki/RGB_color_spaces)
* [HSL and HSV](https://en.wikipedia.org/wiki/HSL_and_HSV) - included together because they are very closely related 
* [CIELUV](https://en.wikipedia.org/wiki/CIELUV)
* [CIELAB](https://en.wikipedia.org/wiki/CIELAB_color_space)

## Color Space Conversion

Mapping between color spaces is often presented rather naively, and many incorrect and incomplete algorithms abound. The [Colourful C# Library](https://github.com/tompazourek/Colourful) by [Tom Pažourek](https://github.com/tompazourek) explores the subject of [color space conversion in depth](https://github.com/tompazourek/Colourful/blob/master/docs/topic-conversion.md) and shares insights as to the [importance of illuminants during conversion](https://github.com/tompazourek/Colourful/blob/master/docs/topic-illuminants.md).

## Stack Overflow Question on Generating Colors

* https://stackoverflow.com/questions/470690/how-to-automatically-generate-n-distinct-colors
* https://stackoverflow.com/questions/1168260/algorithm-for-generating-unique-colors
* https://stackoverflow.com/questions/773226/generate-unique-colours
* https://stackoverflow.com/questions/309149/generate-distinctly-different-rgb-colors-in-graphs
* https://stackoverflow.com/questions/15282580/how-to-generate-a-number-of-most-distinctive-colors-in-r
* https://stackoverflow.com/questions/65013406/how-to-generate-30-distinct-colors-that-are-color-blind-friendly
* https://stackoverflow.com/questions/43044/algorithm-to-randomly-generate-an-aesthetically-pleasing-color-palette

## Stack Overflow Question on Converting Colors

* https://stackoverflow.com/questions/3018313/algorithm-to-convert-rgb-to-hsv-and-hsv-to-rgb-in-range-0-255-for-both
* https://stackoverflow.com/questions/24852345/hsv-to-rgb-color-conversion
* https://stackoverflow.com/questions/2353211/hsl-to-rgb-color-conversion
* https://stackoverflow.com/questions/3597417/php-hsv-to-rgb-formula-comprehension
* https://stackoverflow.com/questions/28058277/android-convert-from-rgb-to-hsv-and-viceversa
* https://stackoverflow.com/questions/359612/how-to-convert-rgb-color-to-hsv

## Color Space Conversion Libraries

* https://github.com/mattrobenolt/colors.py
* https://github.com/gka/chroma.js
* https://github.com/jrus/chromatist
* https://github.com/xav/Grapefruit
* https://github.com/tompazourek/Colourful

## Online Tools
* https://medialab.github.io/iwanthue/
* https://colorbrewer2.org/# 
* https://color.adobe.com/create/color-wheel
* https://www.canva.com/colors/color-wheel/
* https://coolors.co/

## C# HSL Color Class

I wrote my own HSL color class to help with conversion from HSL/HSV colors spaces to RGB in C#. 

```csharp
public struct ColorHSL
{
    public readonly double H; // Hue
    public readonly double S; // Saturation
    public readonly double L; // Lightness 

    public ColorHSL(double h, double s, double l)
        => (H, S, L) = (h, s, l);

    public static implicit operator Color(ColorHSL hsl)
        => hsl.ToColorRGB();

    public static byte ToByte(double d)
        => (byte)(d * 0xFF);

    public static Color CreateRGB(double r, double g, double b)
        => Color.FromArgb(0xFF, ToByte(r), ToByte(g), ToByte(b));

    public double V
        => (1.0 - Math.Abs(2.0 * L - 1.0)) * S;

    public double C 
        => V * S;

    public Color ToColorRGB()
    {
        // https://en.wikipedia.org/wiki/HSL_and_HSV
        var h1 = H / 60.0;
        var x = C * (1.0 - Math.Abs((h1 % 2.0) - 1.0));
        var m = L - C/2.0;
        var cm = C + m;
        var xm = x + m;
        if (h1 < 0)
            return CreateRGB(m, m, m);
        if (h1 < 1)
            return CreateRGB(cm, xm, m);
        if (h1 < 2)
            return CreateRGB(xm, cm, m);
        if (h1 < 3)
            return CreateRGB(m, cm, xm);
        if (h1 < 4)
            return CreateRGB(m, xm, cm);
        if (h1 < 5)
            return CreateRGB(xm, m, cm);
        if (h1 <= 6)
            return CreateRGB(cm, m, xm);
        return CreateRGB(m, m, m);
    }
}
```