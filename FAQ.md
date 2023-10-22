### How can I disable the popup animations on Firefox?

In `animation-open-exclude` and `animation-unmap-exclude` add the following line.

```
animation-open-exclude = [
  "name = 'Firefox'"
];

animation-unmap-exclude = [
  "name = 'Firefox'"
];
```

This disables the popup animations but still lets Firefox have its normal window opening and closing animations.

### `corners-rule` doesn't work if `corner-radius` is set to 0

Easiest way to fix this is just set `corner-radius` to `1`. It looks just the same as zero but still enables the use of `corners-rule`


### Sometimes randomly the wrong animation will play?

This can be caused when you set `animation-for-transient-window`, sometimes window types get muddled and it causes non-transient windows to have the transient window animation in effect overriding the previous set animation type.

You can fix this by simply removing or commenting the option in your config.

```
# animation-for-transient-window = "zoom";
```