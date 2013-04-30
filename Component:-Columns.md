A SASS mixin to turn a group of `<div>`s in to columns.

### Usage

``@include columns($count, $gutter, $bottom-gutter, $borders);``

| Argument         | Type          | Default      |                                            |
|:-----------------|:--------------|:-------------|:-------------------------------------------|
| $count           | *integer*     |              | The number of columns
| $gutter          | *percentage*  | 2%           | The width of the gutter between columns
| $bottom-gutter   | *percentage*  | $gutter      | Optional bottom gutter
| $borders         | *boolean*     | false        | Optional borders between columns

### Examples

Four columns, 5% gutters, 2% bottom gutters, with borders:  
``@include columns(5,5%,2%,true)``

2 columns, 2% gutter, no borders:  
``@include columns(2);``