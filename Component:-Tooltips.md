## Mini Tooltips

Mini tooltips use [Tispy](http://onehackoranother.com/projects/jquery/tipsy/). 
Tooltips will appear on any element with a `data-tooltip` attribute. 

### Example markup:

```html
<span href="#" data-tooltip="This is a tooltip">Tooltip</span>
```

## Mega Tooltips

Mega tooltip anchors require the attribute `data-tooltip-id` and optionally the attribute `data-tooltip-direction` to specify which direction the tooltip appears in. 

`data-tooltip-direction` can use:  
* top
* right
* bottom
* left

### Room for improvement

* Reposition the tooltip if it goes off the edge of the screen
* If it goes off the top of the screen and is an "up" direction tooltip, adjust to "bottom" direction tooltip?

### Example markup

```html
<div class="tooltip-mega" id="tooltip-example-1">
  <h2>Tooltip heading</h2>
  <div>
    <p>This is a larger tooltip that can contain lots of text and images</p>
  </div>
</div>

<span class="tooltip-mega--anchor" data-tooltip-id="tooltip-example-1">Click me to show the tooltip.</span>
```