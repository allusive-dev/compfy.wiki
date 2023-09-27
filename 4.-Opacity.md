## inactive-opacity

_By default this is set to 1.0 (0.0 - 1.0)_

Declares the opacity of unfocused windows.

## frame-opacity

_By default this is set to 1.0 (0.0 - 1.0)_

Declares the opacity of window borders and title-bars.

## inactive-opacity-override

_By default this is set to false (true/false)_

Let inactive opacity set by -i override the `_NET_WM_OPACITY` values of windows.

By enabling this, if you pass in the `-i` argument to picom when running it will instead override the `_NET_WM_OPACITY` of windows.

## active-opacity

_By default this is set to 1.0 (0.0 - 1.0)_

Declares the opacity of focused windows.

## focus-exclude []

_By default this rule-set is empty_

Declare windows that should never be considered to be focused by the compositor.

## opacity-rule []

_By default this rule-set is empty_

Declare windows that should have their opacity hard set. As an example. Where 95 is can be anything between (0 - 100)

```
opacity-rule = [
  "95:class_g    = 'Alacritty'",
];
```
