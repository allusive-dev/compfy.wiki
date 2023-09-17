## Fading

_By default this is set to `true` in the sample config_

_Fade windows in/out when opening/closing and when opacity changes_

The effect of this option changes depending on whether you have animations enabled (animations will be covered later).

With animations the only difference is how windows tend to snap in and out instead of smoothly transitioning as intended(most of the time).

https://github.com/allusive-dev/picom-allusive/assets/99632976/e4e98a28-b42b-4590-887d-7c0ae6acd858


## Fade-In-Step

_By default this is set to `0.03` in the sample config_

_Opacity change between steps while fading in. (0.01 - 1.0)_

Currently unsure what this does but it is recommended to keep it at the default.

## Fade-Out-Step

_By default this is set to `0.03` in the sample config_

_Opacity change between steps while fading out. (0.01 - 1.0)_

Currently unsure what this does but it is recommended to keep it at the default.

## Fade-Delta

_By default this is set to `10` in the sample config)_

_The time between steps in fade step, in milliseconds. ( > 0)_

Currently unsure what this does but it is recommended to keep it at the default.

## Fade-Exclude

_Empty by default_

_Specify a list of windows that should not be faded._

When creating or modifying a list in picom you structure it like such.

```
fade-exclude = [
  "class_g = 'foo'"
]
```

In the example you replace `foo` with the `WM_CLASS` which can be found using the `xprop` command provided by [xorg-xprop](https://archlinux.org/packages/extra/x86_64/xorg-xprop/)

![image](https://github.com/allusive-dev/picom-allusive/assets/99632976/e6bf20fe-5dbb-43e7-9ada-ba2a37f958fd)

Sometimes `xprop` will output multiple class names. If the first class name does not work, try the second one.


### To Be Expanded