Ornament uses font lists for specifying fonts. Here's an example font list:

```scss
$heading-font: (Helvetica, sans-serif)  normal  bold;
```

The list has 3 parts:

1.  font-family
1.  font-style
1.  font-weight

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