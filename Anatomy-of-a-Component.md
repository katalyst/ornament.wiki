Files
-----

Imagine you have a component that looks like this:

```html
<!-- A component named "my-component". -->
<div class="my-component">
  <!-- A subcomponent on the "my-component" component. -->
  <h3 class="my-component--heading">Heading</h3>
  ...
</div>

<!-- A variation of the "my-component" component. -->
<div class="my-component my-component__highlighted">
  ...
</div>

<!-- A different version of the "my-component". -->
<div class="my-component__diff">
  ...
</div>
```

The expectation in Ornament is that the component would have asset files that match the component's name:

```
app/assets/images/components/my-component-bg.png
app/assets/javascripts/components/my-component.js
app/assets/stylesheets/components/_my-component.css.scss
```

Class Names
-----------

Double dashes (`--`) are used to mark subcomponents.  
Double underscores (`__`) are used to mark variations.  

| Class                 | Where to look for SCSS declaration                        |
|-----------------------|-----------------------------------------------------------|
| `navigation`          | `_navigation.css.scss`                                    |
| `navigation__dropdown`| `_navigation.css.scss`                                    |
| `layout--container`   | `_layout.css.scss`                                        |
| `layout-open--header` | `_layout.css.scss` or `_layout-open.css.scss`             |
