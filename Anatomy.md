Overview
--------

Ornament uses this structure:

```
app/assets/javascripts/application.js
app/assets/javascripts/components/...
app/assets/stylesheets/application.css.scss
app/assets/stylesheets/components/...
app/assets/stylesheets/ornament/...
app/views/application/styleguide.html.erb
app/views/layouts/application.html.erb
app/views/layouts/global.html.erb
vendor/app/assets/javascripts/IE9.js
```

Details
-------

### Components

Imagine you have a component that looks like this:

```html
<div class="my-component">
  <h3 class="my-component--heading">Heading</h3>
  ...
</div>
```

The expectation in Ornament is that the component would have asset files that match the component's name:

```
app/assets/images/components/my-component-bg.png
app/assets/javascripts/components/my-component.js
app/assets/stylesheets/components/_my-component.css.scss
```
