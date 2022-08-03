This document provides an overview of all SVG elements (as listed at <https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute>) and whether they are supported by this project.
If the section for an attribute is empty, it is currently unknown whether the element is supported.

## Explanation

- If an attribute is supported on all elements it may be used on, the section will just say ":heavy_check_mark: Full support".
- If an attribute is not supported on any element, the section will just say ":x: Not supported".
- Some attributes might not be supported on all possible elements or they only accept a subset of all possible values. In this case, you will see a table like

`spreadMethod`

|                      | `pad`                        | *All other values* |
|----------------------|------------------------------|--------------------|
| `<linearGradient>`   | :heavy_check_mark: Supported | :x: Not supported  |
| *All other elements* | :x: Not supported            | :x: Not supported  |

*Please note: This table only is an example for support tables. To find out the actual support for the `spreadMethod`-attribute, please take a look [at its section](#spreadmethod).*

## `accent-height`

:warning: This attribute is deprecated. It won't be supported.

## `accumulate`

:x: Not supported

## `additive`

:x: Not supported

## `alignment-baseline`

:x: Not supported

## `alphabetic`

:warning: This attribute is deprecated. It won't be supported.

## `amplitude`

:x: Not supported

## `arabic-form`

:warning: This attribute is deprecated. It won't be supported.

## `ascent`

:warning: This attribute is deprecated. It won't be supported.

## `attributeName`

:x: Not supported

## `attributeType`

:warning: This attribute is deprecated. It won't be supported.

## `azimuth`

:x: Not supported

## `baseFrequency`

:x: Not supported

## `baseline-shift`

:x: Not supported

## `baseProfile`

:warning: This attribute is deprecated. It won't be supported.

## `bbox`

:warning: This attribute is deprecated. It won't be supported.

## `begin`

:x: Not supported

## `bias`

:x: Not supported

## `by`

:x: Not supported

## `calcMode`

:x: Not supported

## `cap-height`

:warning: This attribute is deprecated. It won't be supported.

## `class`

:x: Not supported

## `clip`

:warning: This attribute is deprecated. It won't be supported.

## `clipPathUnits`

:x: Not supported

## `clip-path`

:x: Not supported

## `clip-rule`

:x: Not supported

## `color`

:x: Not supported

## `color-interpolation`

:x: Not supported

## `color-interpolation-filters`

:x: Not supported

## `color-profile`

:warning: This attribute is deprecated. It won't be supported.

## `color-rendering`

:x: Not supported

## `contentScriptType`

:warning: This attribute is deprecated. It won't be supported.

## `contentStyleType`

:warning: This attribute is deprecated. It won't be supported.

## `crossorigin`

:x: Not supported

## `cursor`

:x: Not supported

## `cx`

|                      | *length*                     | *percentage*                    |
|----------------------|------------------------------|---------------------------------|
| `<circle>`           | Partial support (see 1.)     | :x: Not supported               |
| `<ellipse>`          | Partial support (see 1.)     | :x: Not supported               |
| `<radialGradient>`   | :x: Not supported            | :heavy_check_mark: Full support |

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)

## `cy`

See `cx`.

## `d`

|        | M | m | L | l| H| h | V | v | C | c | S | s | Q | q | T | t | A | a | Z | z |
|--------|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `<path>`|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|:heavy_check_mark: Supported|Partial support (see 1.)|Partial support (see 1.)|:heavy_check_mark: Supported|:heavy_check_mark: Supported|

### Known bugs

1. Arcs are not rendered (& translated to bezier curves) properly.

## `decelerate`

:x: Not supported

## `descent`

:warning: This attribute is deprecated. It won't be supported.

## `diffuseConstant`

:x: Not supported

## `direction`

:x: Not supported

## `display`

|                      | `none`                   | `inherit`                | `inline`                        | *All other values*       |
|----------------------|--------------------------|--------------------------|---------------------------------|--------------------------|
| `<g>`, `<svg>`       | Partial support (see 1.) | Partial support (see 2.) | :heavy_check_mark: Full support | Partial support (see 2.) |
| *All other elements* | :x: Not supported        | Partial support (see 2.) | :heavy_check_mark: Full support | Partial support (see 2.) |

1. Elements with `display` set to `none` should not be part of the rendering tree and should therefore not be taken into account when computing bounds. This is currently not implemented. Nevertheless, there is currently no feature that relies on the bounds of `<g>`s or `<svg>`s.
2. At the moment, `inherit` is treated like any value but `none`, so the element will be displayed. However, children of elements with `display` set to `none` should never be displayed, so the wrong interpretation does not cause any visible issues. On export, `inherit` will be exported correctly.
3. Will be displayed like `inline` which should be fine in most cases. No special features like grids are supported.

## `divisor`

:x: Not supported

## `dominant-baseline`

:x: Not supported

## `dur`

:x: Not supported

## `dx`

:x: Not supported

## `dy`

:x: Not supported

## `edgeMode`

:x: Not supported

## `elevation`

:x: Not supported

## `enable-background`

:warning: This attribute is deprecated. It won't be supported.

## `end`

:x: Not supported

## `exponent`

:x: Not supported

## `fill`

|                                                                                             | `freeze`, `remove`             | `currentcolor`                 | `none`                     | Reference to gradient           | Reference to pattern           | `context-fill`, `context-stroke` | Color keywords (e.g. `lime`) | Three digit hex (e.g. `#0f0`) | Six digit hex (e.g. `#0f0`)     | RGB (e.g. `rgb(0, 255, 0)`)     | RGB percentages (e.g. `rgb(0%, 100%, 0%)`) | RGBA (e.g. `rgb(0, 255, 0, 0.5)`) | RGBA percentages (e.g. `rgb(0%, 100%, 0%, 0.5)`) | `transparent`                   | HSL and HSLA               |
|---------------------------------------------------------------------------------------------|--------------------------------|--------------------------------|----------------------------|---------------------------------|--------------------------------|----------------------------------|------------------------------|-------------------------------|---------------------------------|---------------------------------|--------------------------------------------|-----------------------------------|--------------------------------------------------|---------------------------------|----------------------------|
| `<circle>`, `<ellipse>`                                                                     | *Not allowed on this elements* | :x: Not supported (see 1.)     | Partial support (see 3.)   | Partial support (see 4.)        | :x: Not supported (see 5.)     | :x: Not supported                | Partial support (see 6.)     | Not supported                 | :heavy_check_mark: Full support | :heavy_check_mark: Full support | :heavy_check_mark: Full support            | Partial support (see 7.)          | Partial support (see 7.)                         | :heavy_check_mark: Full support | :x: Not supported          |
| `<path>`, `<polygon>`, `<polyline>`, `<rect>`, `<text>`, `<tspan>`                          | *Not allowed on this elements* | :x: Not supported (see 1.)     | Partial support (see 3.)   | :heavy_check_mark: Full support | :x: Not supported (see 5.)     | :x: Not supported                | Partial support (see 6.)     | Not supported                 | :heavy_check_mark: Full support | :heavy_check_mark: Full support | :heavy_check_mark: Full support            | Partial support (see 7.)          | Partial support (see 7.)                         | :heavy_check_mark: Full support | :x: Not supported          |
| `<animate>`, `<animateColor>`, `<animateMotion>`, `<animateTransform>`, `<set>`             | :x: Not supported (see 2.)     | :x: Not supported (see 1., 2.) | :x: Not supported (see 2.) | :x: Not supported (see 2.)      | :x: Not supported (see 2., 5.) | :x: Not supported (see 2.)       | :x: Not supported (see 2.)   | :x: Not supported (see 2.)    | :x: Not supported (see 2.)      | :x: Not supported (see 2.)      | :x: Not supported (see 2.)                 | :x: Not supported (see 2.)        | :x: Not supported (see 2.)                       | :x: Not supported (see 2.)      | :x: Not supported (see 2.) |

1. As the [`color` attribute](#color) is not supported yet, `currentcolor` cannot be used
2. At the moment, there is no support for animations. Therefore, the respective elements and attribute values cannot be used.
3. A fill of `none` will be displayed correctly, but in the export, it will show up as transparent fill (`#00000000`) which might cause some issues.
4. The gradient will only be rendered correctly if the `<circle>` or `<element>` has its upper left corner at `(0, 0)` in the morphic world.
5. Since `<pattern>`s are not supported yet, they cannot be referenced.
6. Color keywords will only be recognized in lowercase, while the color names should be case-insensitive according to the specification.
7. The alpha value will be ignored. This violates the specification, which states that a user agent must ignore unknown properties and must never support certain values partially.

## `fill-opacity`

Partial support

For more details, please take a look at the [opacity](#opacity) attribute.

## `fill-rule`

:x: Not supported

## `filter`

:x: Not supported

## `filterRes`

:warning: This attribute is deprecated. It won't be supported.

## `filterUnits`

:x: Not supported

## `flood-color`

:x: Not supported

## `flood-opacity`

:x: Not supported

## `font-family`

| serif     | sans-serif | installed fonts on the system | all other generic values |
|-----------|------------|-------------------------------|--------------------------|
| :heavy_check_mark: Supported | :heavy_check_mark: Supported  | :heavy_check_mark: Supported                     | :x: Not supported            |

## `font-size`

| *length*                 | *percentage*      |
|--------------------------|-------------------|
| Partial support (see 1.) | :x: Not supported |

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)

## `font-size-adjust`

:x: Not supported

## `font-stretch`

:x: Not supported

## `font-style`

:x: Not supported

## `font-variant`

:x: Not supported

## `font-weight`

:x: Not supported

## `format`

:warning: This attribute is deprecated. It won't be supported.

## `from`

:x: Not supported

## `fr`

:x: Not supported

## `fx`

:x: Not supported

## `fy`

:x: Not supported

## `g1`

:warning: This attribute is deprecated. It won't be supported.

## `g2`

:warning: This attribute is deprecated. It won't be supported.

## `glyph-name`

:warning: This attribute is deprecated. It won't be supported.

## `glyph-orientation-horizontal`

:warning: This attribute is deprecated. It won't be supported.

## `glyph-orientation-vertical`

:warning: This attribute is deprecated. It won't be supported.

## `glyphRef`

:warning: This attribute is deprecated. It won't be supported.

## `gradientTransform`

:x: Not supported

See [this issue](https://github.com/hpi-swa-teaching/SVGMorph/issues/76)

## `gradientUnits`

:x: Not Supported

## `hanging`

:warning: This attribute is deprecated. It won't be supported.

## `height`

|          | auto          | length                         | percentage                 |
|----------|---------------|--------------------------------|----------------------------|
| `<svg>`  | Not supported | Partially supported (see 1.)   | :x: Not supported (see 2.) |
| `<rect>` | Not supported | Partially supported (see 1.)   | :x: Not supported (see 2.) |

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)
2. When a percentage is given, the % is just ignored, and the value is parsed as a number

## `href`

:x: Not supported

## `hreflang`

:x: Not supported

## `horiz-adv-x`

:warning: This attribute is deprecated. It won't be supported.

## `horiz-origin-x`

:warning: This attribute is deprecated. It won't be supported.

## `id`

:heavy_check_mark: Full support

### Please note

- The validity of IDs is not validated. Therefore, invalid IDs may be exported if the original document contained invalid IDs. Invalid IDs include the same ID for multiple elements or IDs with invalid characters.
- Although IDs can be specified and will be parsed for every element, they might not be usable for every purpose, like referencing clip paths. Please refer to the documentation of the attribute you want to supply with IDs of other elements.

## `ideographic`

:warning: This attribute is deprecated. It won't be supported.

## `image-rendering`

:x: Not supported

## `in`

:x: Not supported

## `in2`

:x: Not supported

## `intercept`

:x: Not supported

## `k`

:warning: This attribute is deprecated. It won't be supported.

## `k1`

:x: Not supported

## `k2`

:x: Not supported

## `k3`

:x: Not supported

## `k4`

:x: Not supported

## `kernelMatrix`

:x: Not supported

## `kernelUnitLength`

:warning: This attribute is deprecated. It won't be supported.

## `kerning`

:warning: This attribute is deprecated. It won't be supported.

## `keyPoints`

:x: Not supported

## `keySplines`

:x: Not supported

## `keyTimes`

:x: Not supported

## `lang`

:x: Not supported

## `lengthAdjust`

:x: Not supported

## `letter-spacing`

:x: Not supported

## `lighting-color`

:x: Not supported

## `limitingConeAngle`

:x: Not supported

## `local`

:warning: This attribute is deprecated. It won't be supported.

## `marker-end`

:x: Not supported

## `marker-mid`

:x: Not supported

## `marker-start`

:x: Not supported

## `markerHeight`

:x: Not supported

## `markerUnits`

:x: Not supported

## `markerWidth`

:x: Not supported

## `mask`

:x: Not supported

## `maskContentUnits`

:x: Not supported

## `maskUnits`

:x: Not supported

## `mathematical`

:warning: This attribute is deprecated. It won't be supported.

## `max`

:x: Not supported

## `media`

:x: Not supported

## `method`

:x: Not supported

## `min`

:x: Not supported

## `mode`

:x: Not supported

## `name`

:warning: This attribute is deprecated. It won't be supported.

## `numOctaves`

:x: Not supported

## `offset`

:x: Not supported

## `opacity`

Partial support.

According to the SVG specification, `fill-opacity` and `stroke-opacity` should modify the respective colors.
Therefore, applying these attributes on nested elements *does not* result in a multiplication of the alpha values.

However, the `opacity` attribute should be treated as follows:
Imagine to paint the whole element on a separate canvas and then paint the canvas on the main image.
Therefore, nested `opacity` values *do* result in multiplied values for the inner elements from a viewer's perspective.

At the moment, all three attributes just manipulate the `fill`, `stroke` or both colors of the element they're specified on, so nesting and inheritance will not work as expected.

## `operator`

:x: Not supported

## `order`

:x: Not supported

## `orient`

:x: Not supported

## `orientation`

:warning: This attribute is deprecated. It won't be supported.

## `origin`

:x: Not supported

## `overflow`

:x: Not supported

## `overline-position`

:x: Not supported

## `overline-thickness`

:x: Not supported

## `panose-1`

:warning: This attribute is deprecated. It won't be supported.

## `paint-order`

:x: Not supported

## `path`

:x: Not supported

## `pathLength`

:x: Not supported

## `patternContentUnits`

:x: Not supported

## `patternTransform`

:x: Not supported

## `patternUnits`

:x: Not supported

## `ping`

:x: Not supported

## `pointer-events`

:x: Not supported

## `points`

:heavy_check_mark: Full support

## `pointsAtX`

:x: Not supported

## `pointsAtY`

:x: Not supported

## `pointsAtZ`

:x: Not supported

## `preserveAlpha`

:x: Not supported

## `preserveAspectRatio`

:x: Not supported

## `primitiveUnits`

:x: Not supported

## `r`

|                    | *length*                     | *percentage*            |
|--------------------|------------------------------|-------------------------|
| `<circle>`         | Partially supported (see 1.) | :x: Not supported       |
| `<radialGradient>` | :grey_question: Unknown      | :grey_question: Unknown |

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)
2. The circle is rendered also for negative `<r>` values, which does not conform wit the standard.

## `radius`

:x: Not supported

## `referrerPolicy`

:x: Not supported

## `refX`

:x: Not supported

## `refY`

:x: Not supported

## `rel`

:x: Not supported

## `rendering-intent`

:x: Not supported

## `repeatCount`

:x: Not supported

## `repeatDur`

:x: Not supported

## `requiredExtensions`

:x: Not supported

## `requiredFeatures`

:warning: This attribute is deprecated. It won't be supported.

## `restart`

:x: Not supported

## `result`

:x: Not supported

## `rotate`

:x: Not supported

## `rx`

|                      | `auto`                       | *length*                     | *percentage*      |
|----------------------|------------------------------|------------------------------|-------------------|
| `<ellipse>`          | :x: Not supported            | Partial support (see 1.,2.)     | :x: Not supported |
| `<rect>`             | :x: Not supported            | :x: Not supported            | :x: Not supported |

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)
2. Rendered also for negative values - not conform with standard.

## `ry`

See `rx`.

## `scale`

:x: Not supported

## `seed`

:x: Not supported

## `shape-rendering`

:x: Not supported

## `slope`

:warning: This attribute is deprecated. It won't be supported.

## `spacing`

:x: Not supported

## `specularConstant`

:x: Not supported

## `specularExponent`

:x: Not supported

## `speed`

:x: Not supported

## `spreadMethod`

|                | `pad`                        | *All other values*         |
|----------------|------------------------------|----------------------------|
| *All elements* | :heavy_check_mark: Supported | :x: Not supported (see 1.) |

1. Will fall back to the default value `pad`

## `startOffset`

:x: Not supported

## `stdDeviation`

:x: Not supported

## `stemh`

:warning: This attribute is deprecated. It won't be supported.

## `stemv`

:warning: This attribute is deprecated. It won't be supported.

## `stitchTiles`

:x: Not supported

## `stop-color`

:heavy_check_mark: Fully supported

See `fill` and `stroke` for supported color specifications.

## `stop-opacity`

:heavy_check_mark: Fully supported

## `strikethrough-position`

:x: Not supported

## `strikethrough-thickness`

:x: Not supported

## `string`

:warning: This attribute is deprecated. It won't be supported.

## `stroke`

|                                               | `currentcolor`             | `none`                     | Reference to gradient           | Reference to pattern       | `context-fill`, `context-stroke` | Color keywords (e.g. `lime`) | Three digit hex (e.g. `#0f0`) | Six digit hex (e.g. `#0f0`)     | RGB (e.g. `rgb(0, 255, 0)`)     | RGB percentages (e.g. `rgb(0%, 100%, 0%)`) | RGBA (e.g. `rgb(0, 255, 0, 0.5)`) | RGBA percentages (e.g. `rgb(0%, 100%, 0%, 0.5)`) | `transparent`                   | HSL and HSLA               |
|-----------------------------------------------|----------------------------|----------------------------|---------------------------------|----------------------------|----------------------------------|------------------------------|-------------------------------|---------------------------------|---------------------------------|--------------------------------------------|-----------------------------------|--------------------------------------------------|---------------------------------|----------------------------|
| `<circle>`, `<ellipse>`                       | :x: Not supported (see 1.) | Partial support (see 2.)   | Partial support (see 3.)        | :x: Not supported (see 4.) | :x: Not supported                | Partial support (see 5.)     | Not supported                 | :heavy_check_mark: Full support | :heavy_check_mark: Full support | :heavy_check_mark: Full support            | Partial support (see 6.)          | Partial support (see 6.)                         | :heavy_check_mark: Full support | :x: Not supported          |
| `<path>`, `<polygon>`, `<polyline>`, `<rect>` | :x: Not supported (see 1.) | Partial support (see 2.)   | :heavy_check_mark: Full support | :x: Not supported (see 4.) | :x: Not supported                | Partial support (see 5.)     | Not supported                 | :heavy_check_mark: Full support | :heavy_check_mark: Full support | :heavy_check_mark: Full support            | Partial support (see 6.)          | Partial support (see 6.)                         | :heavy_check_mark: Full support | :x: Not supported          |
| `<text>`, `<tspan>`                           | :x: Not supported (see 7.) | :x: Not supported (see 7.) | :x: Not supported (see 7.)      | :x: Not supported (see 7.) | :x: Not supported (see 7.)       | :x: Not supported (see 7.)   | :x: Not supported (see 7.)    | :x: Not supported (see 7.)      | :x: Not supported (see 7.)      | :x: Not supported (see 7.)                 | :x: Not supported (see 7.)        | :x: Not supported (see 7.)                       | :x: Not supported (see 7.)      | :x: Not supported (see 7.) |

1. As the [`color` attribute](#color) is not supported yet, `currentcolor` cannot be used.
2. A stroke of `none` will be displayed correctly, but in the export, it will show up as transparent stroke (`#00000000`) which might cause some issues.
3. The gradient will only be rendered correctly if the `<circle>` or `<element>` has its upper left corner at `(0, 0)` in the morphic world.
4. Since `<pattern>`s are not supported yet, they cannot be referenced.
5. Color keywords will only be recognized in lowercase, while the color names should be case-insensitive according to the specification.
6. The aplha value will be ignored. This violates the specification, which states that a user agent must ignore unknown properties and must never support certain values partially.
7. Stroked characters (specified with `<text>` or `<tspan>`) are not supported.

## `stroke-dasharray`

:x: Not supported

## `stroke-dashoffset`

:x: Not supported

## `stroke-linecap`

:x: Not supported

## `stroke-linejoin`

:x: Not supported

## `stroke-miterlimit`

:x: Not supported

## `stroke-opacity`

Partial support.

For more details, please take a look at the [opacity](#opacity) attribute.

## `stroke-width`

## `style`

:x: Not supported

## `surfaceScale`

:x: Not supported

## `systemLanguage`

:x: Not supported

## `tabindex`

:x: Not supported

## `tableValues`

:x: Not supported

## `target`

:x: Not supported

## `targetX`

:x: Not supported

## `targetY`

:x: Not supported

## `text-anchor`

:heavy_check_mark: Full support

**Please note:** The interpretation of the `text-anchor` attribute depends on the `direction` attribute, which is currently not supported. Therefore, the default value `ltr` will be assumed.

## `text-decoration`

:x: Not supported

## `text-rendering`

:x: Not supported

## `textLength`

:x: Not supported

## `to`

:x: Not supported

## `transform`

|                                        | `scaleX`                                                        | `scaleY`                                                        | `rotate`                                                        | *All values*                                                    |
|----------------------------------------|-----------------------------------------------------------------|-----------------------------------------------------------------|-----------------------------------------------------------------|-----------------------------------------------------------------|
| `<linearGradient>`, `<radialGradient>` | :x: Not supported (see [gradientTransform](#gradienttransform)) | :x: Not supported (see [gradientTransform](#gradienttransform)) | :x: Not supported (see [gradientTransform](#gradienttransform)) | :x: Not supported (see [gradientTransform](#gradienttransform)) |
| `<text>`, `<tspan>`                    | Will also scale the text along the y axis                       | :x: Ignored, since `scaleX` also scalen on the y axis           | :x: Not supported, element will disappear                       | :heavy_check_mark: Full support                                 |
| *All other elements*                   | :heavy_check_mark: Full support                                 | :heavy_check_mark: Full support                                 | :heavy_check_mark: Full support                                 | :heavy_check_mark: Full support                                 |

## `transform-origin`

:x: Not supported

## `type`

:x: Not supported

## `u1`

:warning: This attribute is deprecated. It won't be supported.

## `u2`

:warning: This attribute is deprecated. It won't be supported.

## `underline-position`

:x: Not supported

## `underline-thickness`

:x: Not supported

## `unicode`

:warning: This attribute is deprecated. It won't be supported.

## `unicode-bidi`

:x: Not supported

## `unicode-range`

:warning: This attribute is deprecated. It won't be supported.

## `units-per-em`

:warning: This attribute is deprecated. It won't be supported.

## `v-alphabetic`

:warning: This attribute is deprecated. It won't be supported.

## `v-hanging`

:warning: This attribute is deprecated. It won't be supported.

## `v-ideographic`

:warning: This attribute is deprecated. It won't be supported.

## `v-mathematical`

:warning: This attribute is deprecated. It won't be supported.

## `values`

:x: Not supported

## `vector-effect`

:x: Not supported

## `version`

:warning: This attribute is deprecated. It won't be supported.

## `vert-adv-y`

:warning: This attribute is deprecated. It won't be supported.

## `vert-origin-x`

:warning: This attribute is deprecated. It won't be supported.

## `vert-origin-y`

:warning: This attribute is deprecated. It won't be supported.

## `viewBox`

:warning: This attribute is deprecated. It won't be supported.

## `viewTarget`

:x: Not supported

## `visibility`

:heavy_check_mark: Full support

**Please note:** Elements with `visibility` set to `collapsed` or `hidden` should still be taken into account when calculating positions. This does not work for `<tspan>` elements and is a known bug. However, it also does not work if the visibility is set to `visible`, so this bug is not related to this attribute.

## `width`

See `height`

## `widths`

:warning: This attribute is deprecated. It won't be supported.

## `word-spacing`

:x: Not supported

## `writing-mode`

:x: Not supported

## `x`

|                      | *length*                          | *percentage*      |
|----------------------|-----------------------------------|-------------------|
| `<rect>`             | :x: Partially supported (see 1.)  | :x: Not supported |
| `<text>`             | :x: Partially supported (see 1.)  | :x: Not supported |
| `<tspan>`            | :x: Partially supported (see 1.)  | :x: Not supported |
| *All other elements* | :x: Not supported                 | :x: Not supported |

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)

## `x-height`

:warning: This attribute is deprecated. It won't be supported.

## `x1`

|                    | number             | length                           | percentage                 |
|--------------------|--------------------|----------------------------------|----------------------------|
| `<line>`           | Supported          | :x: Partially supported (see 1.) | :x: Not supported (see 2.) |
| `<linearGradient>` | Supported (see 3.) | Not supported (see 3.)           | Supported                  |

1. [Not all length units are supported](https://github.com/hpi-swa-teaching/SVGMorph/issues/30)
2. When a percentage is given, the % is just ignored, and the value is parsed as a number
3. this value on a `<linearGradient>` only makes sense when this value is between 0 and 1 and has no length units attached

## `x2`

See `x1`

## `xChannelSelector`

:x: Not supported

## `xlink:actuate`

:x: Not supported

## `xlink:arcrole`

:warning: This attribute is deprecated. It won't be supported.

## `xlink:href`

:warning: This attribute is deprecated. It won't be supported.

## `xlink:role`

:warning: This attribute is deprecated. It won't be supported.

## `xlink:show`

:warning: This attribute is deprecated. It won't be supported.

## `xlink:title`

:warning: This attribute is deprecated. It won't be supported.

## `xlink:type`

:warning: This attribute is deprecated. It won't be supported.

## `xml:base`

:warning: This attribute is deprecated. It won't be supported.

## `xml:lang`

:x: Not supported

## `xml:space`

:warning: This attribute is deprecated. It won't be supported.

## `y`

See `x`.

## `y1`

See `x1`

## `y2`

See `x1`

## `yChannelSelector`

:x: Not supported

## `z`

:x: Not supported

## `zoomAndPan`

:warning: This attribute is deprecated. It won't be supported.
