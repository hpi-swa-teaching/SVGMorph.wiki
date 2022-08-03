This document provides an overview of all SVG elements (as listed at <https://developer.mozilla.org/en-US/docs/Web/SVG/Element>) and wheter they are supported by this project.
Empty sections represent that it is currently unknown whether the element is supported or not.

**Please note:** According to the specification, a user agent should treat all unknown elements as `<g>`. This is not implemented in this project yet.

## `<a>`

:x: Not supported

## `<altGlyph>`

:warning: Deprecated – Won't be supported

## `<altGlyphDef>`

:warning: Deprecated – Won't be supported

## `<altGlyphItem>`

:warning: Deprecated – Won't be supported

## `<animate>`

:x: Not supported

## `<animateColor>`

:warning: Deprecated – Won't be supported

## `<animateMotion>`

:x: Not supported

## `<animateTransform>`

:x: Not supported

## `<circle>`

Partial support

### Known Bugs

See `<ellipse>`

## `<clipPath>`

:x: Not supported

## `<cursor>`

:warning: Deprecated – Won't be supported

## `<defs>`

Supported.

Often used in combination with `<use>`.

Referecing of elements (in `<defs>`) works via their `id`.

## `<desc>`

:x: Not supported

## `<discard>`

:x: Not supported

## `<ellipse>`

Partial support

### Known Bugs

These defects are related to the bezier-based rendereing approach.
We chose this approach to fix [!12](https://github.com/hpi-swa-teaching/SVGMorph/issues/12).
The build-in stroke methods use square stencils, resulting in incorrect renderings for significant `border-width`s.

* [Gradients are not properly supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/67)
* [Large `border-width`s are rendered incorrectly](https://github.com/hpi-swa-teaching/SVGMorph/issues/66)

## `<feBlend>`

:x: Not supported

## `<feColorMatrix>`

:x: Not supported

## `<feComponentTransfer>`

:x: Not supported

## `<feComposite>`

:x: Not supported

## `<feConvolvematrix>`

:x: Not supported

## `<feDiffuseLighting>`

:x: Not supported

## `<feDisplacementMap>`

:x: Not supported

## `<feDistantLight>`

:x: Not supported

## `<feDropShadow>`

:x: Not supported

## `<feFlood>`

:x: Not supported

## `<feFuncA>`

:x: Not supported

## `<feFuncB>`

:x: Not supported

## `<feFuncG>`

:x: Not supported

## `<feFuncR>`

:x: Not supported

## `<feGaussianBlur>`

:x: Not supported

## `<feImage>`

:x: Not supported

## `<feMerge>`

:x: Not supported

## `<feMergeNode>`

:x: Not supported

## `<feMorphology>`

:x: Not supported

## `<feOffset>`

:x: Not supported

## `<fePointLight>`

:x: Not supported

## `<feSpecularLighting>`

:x: Not supported

## `<feSpotLight>`

:x: Not supported

## `<feTile>`

:x: Not supported

## `<feTurbulence>`

:x: Not supported

## `<filter>`

:x: Not supported

## `<font>`

:warning: Deprecated – Won't be supported

## `<font-face>`

:warning: Deprecated – Won't be supported

## `<font-face-format>`

:warning: Deprecated – Won't be supported

## `<font-face-name>`

:warning: Deprecated – Won't be supported

## `<font-face-src>`

:warning: Deprecated – Won't be supported

## `<font-face-uri>`

:warning: Deprecated – Won't be supported

## `<foreignObject>`

:x: Not supported

## `<g>`

Partial supported

### Known Bugs

* While scaling/ transforming the morph graphic artifacts occour.


## `<glyph>`

:warning: Deprecated – Won't be supported

## `<glyphRef>`

:warning: Deprecated – Won't be supported

## `<hatch>`

:x: Not supported

Not included in SVG 2 and browsers.

## `<hatchpath>`

:x: Not supported

Not included in SVG 2 and browsers.

## `<hkern>`

:warning: Deprecated – Won't be supported

## `<image>`

Not supported

## `<line>`

Partial support

### Known bugs

* when not parallel to x/y axis: line ending is a peak (>) - should be truncated (|)

## `<linearGradient>`

Partial support

### Known bugs

* not drawn properly
* does not differentiate different settings for `gradientUnits`
* behaves "weirdly" when canvas is transformed. Changes, but not as expected.

## `<marker>`

:x: Not supported

## `<mask>`

:x: Not supported

## `<metadata>`

:x: Not supported

## `<missing-glyph>`

:warning: Deprecated – Won't be supported

## `<mpath>`

:x: Not supported

## `<path>`

Partial support

### Known bugs

* mainly depend on what is supported by `<d>` attribute

## `<pattern>`

:x: Not supported

## `<polygon>`

Partial support

### Known bugs

1. Big `<stroke>` adds additional corners to e.g. haxagons. Might be related to `<line>` and `<polyline>` issues.

## `<polyline>`

Partial support

### Known bugs

* default attributes not yet implemented.
* line ending is a peak (>) - should be truncated (|) (see `<line>`)

## `<radialGradient>`

Partial support

### Known bugs

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)
2. When rendering circles or ellipses using our new bezier-based rendering methods, the position of gradients is currently not set correctly

## `<rect>`

Partial support

### Known bugs

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)
2. `auto` value is not supported
* all attributes not fully implemented


## `<script>`

:x: Not supported

## `<set>`

:x: Not supported

## `<stop>`

:x: Not supported

## `<style>`

:x: Not supported

## `<svg>`

Partial support

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)
2. Only top level `<svg>` tags are supported
3. The first two values of the viewBox specify the location of the SVGMorph when created, the last two values the width and height (which are ignored if width and height are set)

## `<switch>`

:x: Not supported

## `<symbol>`

:x: Not supported

## `<text>`

Partial support

### Known bugs

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)
2. Partial support for transformation.
    * Font just scales in both directions at a time and only when element is scaled along x-axis. So text cannot be stretched in either direction.
    * Rotation makes the text (element) disappear.

## `<textPath>`

:x: Not supported

## `<title>`

:x: Not supported

## `<tref>`

:warning: Deprecated – Won't be supported

## `<tspan>`

Partial support

### Known Bugs

* `<tspan>`s without a position specified, will always be placed at the position of the surrounding `<text>` element rather than at the correct position in the text flow.

## `<use>`

:x: Not supported.

## `<view>`

:x: Not supported

## `<vkern>`

:warning: Deprecated – Won't be supported
