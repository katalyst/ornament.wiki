Colour sets provide a simple way of specifying a colour theme. A colour set looks like this:

```scss
$default-colors:  #fff #333 #66f #ccf;
```

A colour set has 2-4 parts:

1.  background colour
1.  foreground colour
1.  link colour (optional, defaults to foreground colour)
1.  hover colour (optional, defaults to link colour)

You can work with colour set with these functions:

- `background-color`
- `foreground-color`
- `link-color`
- `hover-color`

And these mixins:

- `simple-link-colors` ("ornament/utilities/simple-link-colors")
- `color-set` ("ornament/utilities/simple-link-colors")
