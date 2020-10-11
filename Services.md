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
| Parameter    | Required | Type           | Description                                      | Example                   |   Default  |
|--------------|:--------:|----------------|--------------------------------------------------|---------------------------|:----------:|
| `entity_id`  |    Yes   | string or list | Entity ID(s) of the light(s) you wish to change. | `light.lamp`              |      -     |
| `mode`       |    No    | string         | Changes the color space for the returned color.  | `rgb_color` or `hs_color` | `hs_color` |
| `same_color` |    No    | boolean        | Set all lights to the same color.                | `true` or `false`         |   `false`  |

### Usage with multiple lights
---
If a list is passed for `entity_id` (multiple lights) in either service, they will be set to *different* colors, unless your service call contains `same_color: true`, which will cause it to set all the desired lights to the same color.

For matched colors, the default behavior is to assign the first light in the list to the "most colorful" (as defined in [Measuring Colorfulness in Natural Images](https://infoscience.epfl.ch/record/33994/files/HaslerS03.pdf)) color, with each successive light being the next most colorful. This approach typically results in either:

 * Each light representing a different vibrant color from the supplied image
 * Each light being a different shade of a single vibrant color

Depending on how many different distinct colors are found in the image.

For random colors, the default behavior is to set each light to a different random color.