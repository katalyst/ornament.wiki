### Notes

* CSS-only accordion component
* Not compatible with IE8 or below or iOS4
* `type=radio` can be swapped for `type=checkbox` to allow for multiple panes open at the same time
* Add `checked` to one of the inputs to show that pane by default
* If using more than one accordion on a single page, make sure you change the `name` attribute of the inputs. They need to have one unique name for each accordion. 

### Example markup

```html
<div class="accordion">
  <div>
    <input id="accordion--pane-1" name="accordion" type="radio" />
    <label for="accordion--pane-1">Pane 1</label>
    <div class="accordion--pane">
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Eveniet, aperiam, provident, quo, rem repellat ipsam cum magni autem odit animi voluptatibus et nostrum similique recusandae repellendus impedit id! Laborum, quisquam?</p>
    </div>
  </div>
  <div>
    <input id="accordion--pane-2" name="accordion" type="radio" />
    <label for="accordion--pane-2">Pane 2</label>
    <div class="accordion--pane">
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quis, quo, sunt dolore necessitatibus nemo omnis quaerat ut aliquam doloremque blanditiis ipsam voluptates modi impedit quasi culpa aperiam dolor voluptatibus iusto.</p>
    </div>
  </div>
</div>
```