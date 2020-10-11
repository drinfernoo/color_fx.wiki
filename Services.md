Color FX currently exposes two services: one for matching lights to prominent colors in an image, and one for turning them to a random color.

**color_fx.turn_light_to_matched_color**
Changes the specified light(s) to match a prominent color from the image specifed.
| Parameter    | Required | Type           | Description                                      | Example                                      |    Default   |
|--------------|:--------:|----------------|--------------------------------------------------|----------------------------------------------|:------------:|
| `entity_id`  |    Yes   | string or list | Entity ID(s) of the light(s) you wish to change. | `light.lamp`                                 |       -      |
| `url`        |    Yes   | url            | URL of an image to use for color recognition.    | https://f4.bcbits.com/img/a0581187129_10.jpg |       -      |
| `mode`       |    No    | string         | Changes the recognition mode.                    | `recognized` or `complementary`              | `recognized` |
| `same_color` |    No    | boolean        | Set all lights to the same color.                | `true` or `false`                            |    `false`   |

**color_fx.turn_light_to_random_color**
Changes the specified light(s) to a random color.
| Parameter     | Required | Type           | Description                                      | Example                   |   Default  |
|---------------|:--------:|----------------|--------------------------------------------------|---------------------------|:----------:|
| `entity_id`   |    Yes   | string or list | Entity ID(s) of the light(s) you wish to change. | `light.lamp`              |      -     |
| `mode`        |    No    | string         | Changes the color space for the returned color.  | `rgb_color` or `hs_color` | `hs_color` |
| `range_hue`   |    No    | int list       | Clamp hue value in the specified range.          | `20, 120`                 |  `0, 360`  |
| `range_sat`   |    No    | int list       | Clamp saturation value in the specified range.   | `90`                      |  `80, 100` |
| `range_red`   |    No    | int list       | Clamp red value in the specified range.          | `192, 240`                |  `0, 255`  |
| `range_green` |    No    | int list       | Clamp green value in the specified range.        | `32, 168`                 |  `0, 255`  |
| `range_blue`  |    No    | int list       | Clamp blue value in the specified range.         | `27, 255`                 |  `0, 255`  |
| `same_color`  |    No    | boolean        | Set all lights to the same color.                | `true` or `false`         |  `false`   |

### Usage with multiple lights
---
If a list is passed for `entity_id` (multiple lights) in either service, they will be set to *different* colors, unless your service call contains `same_color: true`, which will cause it to set all the desired lights to the same color.

For matched colors, the default behavior is to assign the first light in the list to the "most colorful" (as defined in [Measuring Colorfulness in Natural Images](https://infoscience.epfl.ch/record/33994/files/HaslerS03.pdf)) color, with each successive light being the next most colorful. This approach typically results in either:

 * Each light representing a different vibrant color from the supplied image
 * Each light being a different shade of a single vibrant color

Depending on how many different distinct colors are found in the image.

For random colors, the default behavior is to set each light to a different random color.

### Color in Range
---
In order to produce a random color *within some range*, leverage the `range_hue`, `range_sat`, `range_red`, `range_green`, and/or `range_blue` parameters in your service call.

Each of these parameters take a list of integers within which to clamp the respective values. If the list has only one element, that value **will not** be randomized. Conversely, if the list is longer than two elements, any extra elements **will be ignored**. All values will be clamped to their natural minimum and maximum values (0-360 for hue, 0-100 for saturation, and 0-255 for RGB values), if the specified range is too large in either direction.

This example service call will clamp the red value between 192 and 240, the green value between 32 and 168, and the blue value between 27 and 255.
```yaml
service: color_fx.turn_light_to_random_color
data:
  entity_id: light.lamp
  mode: rgb_color
  range_red:
    - 192
    - 240
  range_green:
    - 32
    - 168
  range_blue:
    - 27
    - 255
```

In this example, only the hue is randomized, within a range of 20 to 120, keeping saturation constant at 90.
```yaml
service: color_fx.turn_light_to_random_color
data:
  entity_id: light.lamp
  range_hue:
    - 20
    - 120
  range_sat:
    - 90
```