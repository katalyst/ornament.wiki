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
<div class="my-component my-component-highlighted">
  ...
</div>
<!-- A different version of the "my-component". -->
<div class="my-component-diff">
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

Imagine we have a `navigation` component:

```html
<nav class="navigation">
  ...
</nav>
```

A variation of this component would be done like so:

```html
<nav class="navigation navigation-dropdown">
</nav>
```

> **Note**: Variations can be used as extensions to a class, or as standalone classes.
> For example, both of these are legitimate variations of a component:
>
> ```html
> <div class="header">
>   ...
> </div>
> <!-- standalone class -->
> <div class="header-special">
>   ...
> </div>
> ```
>
> ```html
> <a class="button">
>   ...
> </div>
> <!-- extension of the button class -->
> <a class="button button-secondary">
>   ...
> </a>
> ```

Subcomponents are done like this:

```html
<nav class="navigation">
  <ul>
    <li class="navigation--important-item">...</li>
  </ul>
</nav>
```