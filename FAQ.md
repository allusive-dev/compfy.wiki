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
