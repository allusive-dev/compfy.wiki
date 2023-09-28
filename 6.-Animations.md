The part of the wiki you have probably all come for.

## animations

_By default this option is set to `true`_(true/false)

_Toggles whether animations should be used for windows_


## animation-stiffness

_By default this is set to `100`_

_Changes the stiffness of animations_

What stiffness basically is inferring is how much the window geometry will be stretched when opening/closing windows. It's best illustrated in the video below.

https://github.com/allusive-dev/picom-allusive/assets/99632976/0a7c6d8d-3ef7-433f-948d-ed3de4a18e90

As you can see with a higher stiffness the windows go to the final animation position faster resulting in a snappier looking transition.

## animation-window-mass

_By default this is set to `0.5`_

_Changes the mass of windows_

Again here I will play a short slip to show you how changing the mass of windows affects the animation.

https://github.com/allusive-dev/picom-allusive/assets/99632976/f3ec7e98-9ced-4e77-a795-027884c90943

As you can see modifying the mass of windows makes them virtually heavier and therefore slower to animate.

## animation-dampening

_By default this is set to `10`_

_Changes the dampening applied to windows during the animation_

This setting basically does what it says. It dampens the animation of windows.

https://github.com/allusive-dev/picom-allusive/assets/99632976/fe193ff5-5644-4084-b476-f744daa9b1db

You can observe that the more windows are dampened, the slower/softer they come into and out of view.

## animation-clamping

_By default this is set to `false`_ (true/false)

_Toggles window clamping_

Stop the animation from making the window exceed its set geometry. Shoutout to [@thecodsman](https://github.com/thecodsman) for finding this out.

Basically if you are using a animation setting that would make the window extend larger than it would be after the animation has played then it will cut the animation off once the window reaches its natural size.

## animation-for-open-window

_By default this is set to `zoom`_

Options:
- `fly-in` _Newly opened windows will fly in from a random position on the edge of the screen_
- `zoom` _Newly opened windows will zoom in from the center point of wherever they were going to appear_
- `slide-up` _Newly opened windows will slide up from the bottom of screen_
- `slide-down` _Newly opened windows will slide down from the top of the screen_
- `slide-left` _Newly opened windows will slide in from the right of where they are opened_
- `slide-right` _Newly opened windows will slide in from the left of where they are opened_
- `auto` _Newly opened windows will not have an animation_

Feel free to play around with these options to see which animation you prefer.

## animation-for-unmap-window

_By default this is set to `zoom`_

_Defines the animation for when windows are closed/killed_

Options:
- `fly-in` _Newly closed windows will fly out to a random position on the edge of the screen_
- `zoom` _Newly closed windows will zoom out from the center point of the window_
- `slide-up` _Newly closed windows will slide up from where they were closed_
- `slide-down` _Newly closed windows will slide down from where they were closed_
- `slide-left` _Newly closed windows will slide out from the right of where they are opened_
- `slide-right` _Newly closed windows will slide out from the left of where they are opened_
- `auto` _Newly closed windows will not have an animation_

Feel free to play around with these options to see which animation you prefer.

## animation-for-workspace-switch-in

_By default this is set to `zoom`_

Options:
- `fly-in` _Windows will fly in/out from a random position on the edge of the screen_
- `zoom` _Windows will zoom in/out from the center point of wherever they were going to appear_
- `slide-up` _Windows will slide up from the bottom of screen_
- `slide-down` _Windows will slide down from the top of the screen_
- `slide-left` _Windows will slide in/out from the right of where they are opened_
- `slide-right` _Windows will slide in/out from the left of where they are opened_
- `auto` _Windows will not have an animation_

Feel free to play around with these options to see which animation you prefer.

## animation-for-workspace-switch-out

_By default this is set to `zoom`_

Options:
- `fly-in` _Windows will fly in/out from a random position on the edge of the screen_
- `zoom` _Windows will zoom in/out from the center point of wherever they were going to appear_
- `slide-up` _Windows will slide up from the bottom of screen_
- `slide-down` _Windows will slide down from the top of the screen_
- `slide-left` _Windows will slide in/out from the right of where they are opened_
- `slide-right` _Windows will slide in/out from the left of where they are opened_
- `auto` _Windows will not have an animation_

Feel free to play around with these options to see which animation you prefer.

## animation-open-exclude

_By default this rule-set is empty_

Define windows that will not render any open animation.

Example
```
animation-open-exclude [
  "class_g = 'Alacritty'"
];
```

## animation-unmap-exclude

_By default this rule-set is empty_

Define windows that will not render any closing animation.

Example
```
animation-unmap-exclude [
  "class_g = 'Alacritty'"
];
```