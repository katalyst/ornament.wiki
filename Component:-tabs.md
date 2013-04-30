### Features

* Can have multiple, independent tabbed modules on a single page

### Notes

* Javascript required, all tabs visible if javascript isn't available
* Reliant on the navigation component for horizontal nav styling

### Sample markup

```html
<div class="tabbed">
  <nav class="tabs--nav navigation navigation-horizontal" role="navigation">
    <ul>
      <li><a href="#" data-show="tab1">Tab #1</a></li>
      <li><a href="#" data-show="tab2">Tab #2</a></li>
      <li><a href="#" data-show="tab3">Tab #3</a></li>
    </ul>
  </nav>

  <div class="tabs--panes">
    <div id="tab1">
      <h2>Tab #1</h2>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Qui, atque a natus ab inventore sed quos! Vero, minus porro ullam veniam amet illo soluta earum recusandae unde architecto natus ut.</p>
    </div>
    <div id="tab2">
      <h2>Tab #2</h2>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Qui, atque a natus ab inventore sed quos! Vero, minus porro ullam veniam amet illo soluta earum recusandae unde architecto natus ut.</p>
    </div>
    <div id="tab3">
      <h2>Tab #3</h2>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Qui, atque a natus ab inventore sed quos! Vero, minus porro ullam veniam amet illo soluta earum recusandae unde architecto natus ut.</p>
    </div>
  </div>
</div>
```