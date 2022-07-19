This document provides an overview of all SVG elements (as listed at <https://developer.mozilla.org/en-US/docs/Web/SVG/Element>) and wheter they are supported by this project.
Empty sections represent that it is currently unknown whether the element is supported or not.

**Please note:** According to the specification, a user agent should treat all unknown elements as `<g>`. This is not implemented in this project yet.

## `<a>`

Not supported

## `<altGlyph>`

:warning: Deprecated – Won't be supported

## `<altGlyphDef>`

:warning: Deprecated – Won't be supported

## `<altGlyphItem>`

:warning: Deprecated – Won't be supported

## `<animate>`

Not supported

## `<animateColor>`

:warning: Deprecated – Won't be supported

## `<animateMotion>`

Not supported

## `<animateTransform>`

Not supported

## `<circle>`

Partially supported

| Attribute | cx                           | cy                           | r                            | pathLength        |
|-----------|------------------------------|------------------------------|------------------------------|-------------------|
| Support   | Partially supported (see 1.) | Partially supported (see 1.) | Partially supported (see 1., 2.) | :X: Not Supported |

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)
2. The circle is rendered also for negative `r` values, which does not conform wit the standard.

### Known Bugs

See `<ellipse>`

## `<clipPath>`

Not supported

## `<cursor>`

:warning: Deprecated – Won't be supported

## `<defs>`

Supported.

Often used in combination with `<use>`.

Referecing of elements (in `<defs>`) works via their `id`.

## `<desc>`

Not supported

## `<discard>`

Not supported

## `<ellipse>`

Partially supported

| Attribute | cx                           | cy                           | rx                           | ry                           | pathLength        |
|-----------|------------------------------|------------------------------|------------------------------|------------------------------|-------------------|
| Support   | Partially supported (see 1.) | Partially supported (see 1.) | Partially supported (see 1., 2.) | Partially supported (see 1., 2.) | :x: Not Supported |

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)
2. `auto` value is not supported.

### Known Bugs

These defects are related to the bezier-based rendereing approach.
We chose this approach to fix [!12](https://github.com/hpi-swa-teaching/SVGMorph/issues/12).
The build-in stroke methods use square stencils, resulting in incorrect renderings for significant `border-width`s.

* [Gradients are not properly supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/67)
* [Large `border-width`s are rendered incorrectly](https://github.com/hpi-swa-teaching/SVGMorph/issues/66)

## `<feBlend>`

Not supported

## `<feColorMatrix>`

Not supported

## `<feComponentTransfer>`

Not supported

## `<feComposite>`

Not supported

## `<feConvolvematrix>`

Not supported

## `<feDiffuseLighting>`

Not supported

## `<feDisplacementMap>`

Not supported

## `<feDistantLight>`

Not supported

## `<feDropShadow>`

Not supported

## `<feFlood>`

Not supported

## `<feFuncA>`

Not supported

## `<feFuncB>`

Not supported

## `<feFuncG>`

Not supported

## `<feFuncR>`

Not supported

## `<feGaussianBlur>`

Not supported

## `<feImage>`

Not supported

## `<feMerge>`

Not supported

## `<feMergeNode>`

Not supported

## `<feMorphology>`

Not supported

## `<feOffset>`

Not supported

## `<fePointLight>`

Not supported

## `<feSpecularLighting>`

Not supported

## `<feSpotLight>`

Not supported

## `<feTile>`

Not supported

## `<feTurbulence>`

Not supported

## `<filter>`

Not supported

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

Not supported

## `<g>`
Partially supported

### Known Bugs
* While scaling/ transforming the morph graphic artifacts occour.


## `<glyph>`

:warning: Deprecated – Won't be supported

## `<glyphRef>`

:warning: Deprecated – Won't be supported

## `<hatch>`

Not supported

Not included in SVG 2 and browsers.

## `<hatchpath>`

Not supported

Not included in SVG 2 and browsers.

## `<hkern>`

:warning: Deprecated – Won't be supported

## `<image>`
Not supported

## `<line>`
Partially supported

### Known bugs
* transforms (scaling, moving) of the canvas show no effect
* when not parallel to x/y axis: line ending is a peak (>) - should be truncated (|)

## `<linearGradient>`

Not supported

### Known bugs
* not drawn properly
* behaves "weirdly" when canvas is transformed. Changes, but not as expected.

## `<marker>`

Not supported

## `<mask>`

Not supported

## `<metadata>`

Not supported

## `<missing-glyph>`

:warning: Deprecated – Won't be supported

## `<mpath>`

Not supported

## `<path>`

| Attribute |
|-----------|
| Support   |

## `<pattern>`

Not supported

## `<polygon>`

| Attribute |
|-----------|
| Support   |

## `<polyline>`

### Known bugs
* line ending is a peak (>) - should be trancated (|) (see `<line>`)

## `<radialGradient>`

| Attribute |
|-----------|
| Support   |

## `<rect>`

| Attribute | x                            | y                            | width                        | height                       | rx                | ry                | pathLength        |
|-----------|------------------------------|------------------------------|------------------------------|------------------------------|-------------------|-------------------|-------------------|
| Support   | Partially supported (see 1.) | Partially supported (see 1.) | Partially supported (see 1., 2.) | Partially supported (see 1., 2.) | :X: Not Supported | :X: Not Supported | :X: Not Supported |

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)
2. `auto` value is not supported
3. transforms (scaling, moving) of the canvas show no effect (see `<line>`)

## `<script>`

Not supported

## `<set>`

Not supported

## `<stop>`

Not supported

## `<style>`

Not supported

## `<svg>`

| Attribute | x             | y             | width                        | height                       | viewBox              | preserveAspectRatio | baseProfile                               | contentScriptType                         | contentStyleType                          | version                                   |
|-----------|---------------|---------------|------------------------------|------------------------------|----------------------|---------------------|-------------------------------------------|-------------------------------------------|-------------------------------------------|-------------------------------------------|
| Support   | Not supported | Not supported | Partially supported (see 1.) | Partially supported (see 1.) | Supported (see 3.)   | Not supported       | :warning: Deprecated – Won't be supported | :warning: Deprecated – Won't be supported | :warning: Deprecated – Won't be supported | :warning: Deprecated – Won't be supported |

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)
2. Only top level `<svg>` tags are supported
3. The first two values specify the location of the SVGMorph when created, the last two values the width and height (which are ignored if width and height are set)

## `<switch>`

Not supported

## `<symbol>`

Not supported

## `<text>`

| Attribute | x                            | y                            | dx                 | dy                | rotate            | lengthAdjust       | textLength         |
|-----------|------------------------------|------------------------------|--------------------|-------------------|-------------------|--------------------|--------------------|
| Support   | Partially supported (see 1.) | Partially supported (see 1.) | :x: Not supported  | :x: Not supported | :x: Not supported |  :x: Not supported |  :x: Not supported |

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)

## `<textPath>`

Not supported

## `<title>`

Not supported

## `<tref>`

:warning: Deprecated – Won't be supported

## `<tspan>`

Partial support

### Known Bugs

- `<tspan>`s without a position specified, will always be placed at the position of the surrounding `<text>` element rather than at the correct position in the text flow.

## `<use>`

Not supported.

## `<view>`

Not supported

## `<vkern>`

:warning: Deprecated – Won't be supported
