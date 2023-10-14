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
