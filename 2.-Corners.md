## Corners-Radius

_By default this is set to 12 in the sample config_

Adjusts the window corner rounding in pixels.

## Rounded-Corners-Exclude

_By default this rule-set is empty_

Here you can declare rules of what windows will. not have their borders rounded. This can be good for some games that go full screen but still have rounded borders according to your config.

Here is an example

```
rounded-corners-exclude = [
  "class_g = 'Alacritty'",
];
```