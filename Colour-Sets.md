Colour sets provide a simple way of specifying a colour theme. A colour set looks like this:

```scss
$default-colors: #fff #333 #66f #ccf;
```

A colour set has 2-4 parts:

1.  background colour
1.  foreground colour
1.  link colour (optional, defaults to foreground colour)
1.  hover colour (optional, defaults to link colour)

You can extract specific colours from a colour set with one of these functions:

- `background-color($set)`
- `foreground-color($set)`
- `link-color($set)`
- `hover-color($set)`

You can apply colour sets using these mixins:

- `@include simple-link-colors($set);` ("ornament/utilities/simple-link-colors")
- `@include color-set($set);` ("ornament/utilities/simple-link-colors")

This makes it easy to override colours:

```scss
$outside-colors: #000 #fff;
$inside-colors: #fff #000 #f00 #0f0;

.my-component {
  @include color-set($outside-colors);
  > div {
    @include color-set($inside-colors);
  }
}
```
