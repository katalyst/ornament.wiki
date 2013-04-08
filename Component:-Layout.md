Features:

- centre content
- pin the footer to the bottom of the screen
- add a mobile "tray" for lower screen sizes that can be toggled by the user

Things the layout component does **not** do:

- columns/asides etc
- navigation style/markup

### Sample Markup

```html
<body>

  <div class="layout">

    <div class="layout--mobile-tray">
      mobile tray
    </div>

    <div class="layout--content">

      <header class="layout--mobile-header">
        <button class="layout--switch">open navigation</button>
        mobile header
      </header>

      <div class="layout--container">
        <header class="layout--desktop-header">
          <div class="layout--container">
            desktop header
          </div>
        </header>
      </div>

      <div class="layout--container">
        <section class="layout--main" role="main">
          <div class="layout--container">
            main
          </div>
        </section>
      </div>

      <footer class="layout--mobile-footer">
        mobile footer
      </footer>

    </div>

    <footer class="layout--desktop-footer">
      <div class="layout--container">
        desktop footer
      </div>
    </footer>

  </div>

</body>
```

**NOTE**: All `DIV` elements with a _layout--container_ class are optional. Sometimes you'll want to use in the inner element as the container, other times you'll want to use to outer.