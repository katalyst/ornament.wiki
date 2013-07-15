### Font Lists

Ornament uses font lists for specifying fonts. Here's an example font list:

```scss
$heading-font: (Helvetica, sans-serif)  normal  bold;
```

The list has 3 parts:

1.  font-family
2.  font-style
3.  font-weight

Coupled with the `font` mixin ("ornament/utilities/font") fonts can easily be specified and overridden:

```scss
$heading-font:    (EmbbededFont, sans-serif) normal bold;
$subheading-font: (Helvetica, sans-serif)    italic bold;

h1 {
  @include font($heading-font);
  > span {
    @include font($subheading-font);
  }
}
```

### Woking with Embedded Fonts

Font lists a specifically designed to work with embedded fonts. If you have a font embedded like so:

```scss
@font-face {
  font-family: "My Font";
    src: url("my-font.eot");
    src: url("my-font.eot?#iefix") format("embedded-opentype"),
         url("my-font.woff") format("woff"),
         url("my-font.ttf") format("truetype"),
         url("my-font.svg#my-font") format("svg");
  font-style: italic;
  font-weight: 800;
}
```

You can then specify a font list for using it like this:

```scss
$my-font: ("My Font", sans-serif) italic 800;
```

And use it safely (and correctly) like this:

```scss
p {
  @include font($my-font);
}
```

### Typeface Lists

Typeface lists are to font lists. Here's an example:

```scss
$heading-typeface: $heading-font 24px 1.5;
```

The list has 3 parts:

1.  font
2.  font-size
3.  line-height

Coupled with the `typeface` mixin ("ornament/utilities/typeface") typefaces can easily be specified and overridden:

```scss
$heading-typeface:    $heading-font 24px 1.5;
$subheading-typeface: $heading-font 12px 1.0;

h1 {
  @include typeface($heading-typeface);
  > span {
    @include typeface($subheading-typeface);
  }
}
```