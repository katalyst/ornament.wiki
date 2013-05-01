A SASS mixin to turn a group of `<div>`s in to columns.

### Usage

``@include columns($count, $gutter, $bottom-gutter, $borders);``

| Argument         | Type          | Default      |                                            |
|:-----------------|:--------------|:-------------|:-------------------------------------------|
| $count           | *integer*     |              | The number of columns
| $gutter          | *percentage*  | 2%           | The width of the gutter between columns
| $bottom-gutter   | *percentage*  | $gutter      | Optional bottom gutter override
| $borders         | *boolean*     | false        | Optional borders between columns

### Examples

Four columns, 5% gutters, 2% bottom gutters, with borders:  
``@include columns(5,5%,2%,true);``

2 columns, 2% gutter, no borders:  
``@include columns(2);``

### Sample markup

```html
<div class="example-columns-1">
  <div>
    <h3>Heading</h3>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Delectus, modi adipisci unde veritatis aliquam rem at animi fuga natus cupiditate in recusandae iusto earum pariatur eaque voluptates quis necessitatibus quos!</p>
  </div>
  <div>
    <h3>Heading</h3>
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Delectus, modi adipisci unde veritatis aliquam rem at animi fuga natus cupiditate in recusandae iusto earum pariatur eaque voluptates quis necessitatibus quos!</p>
  </div>
</div>
```

```css
.example-column-1 {
  @include columns(2);
}
```