## Syntax and Formatting

* Indents should be two spaces, not tabs. 
* Each selector should be on its own line. 
* Each attribute and value pair should be separated by one space. 
* Each attribute and value pair should be on its own line. 
* There should be a space between the last selector and the opening brace.  
* Selectors should always be classes. Data attribute selectors are also acceptable. Id selectors should only ever be used as a last resort. 
* Only use `!important` as an absolute last resort.  

```css
.example-1
.example-2,
.example-2 .example-2--child {
  attribute: value;
}
```

* Sass nesting shouldn't go deeper than three levels. Media-queries are the only exception. 

```css
.example {
  .example-1 {
    .example-2 {
      // max sass depth

      @include media-query(800px) {
        // media-query exception
      }
    }
  }
}
```

* Zeros should never have a unit. 0px, 0em, 0vh are all the same as just 0. 
* When trying to calculate a negative number, times the number by a negative number at the end, rather than adding a hyphen and stringifying the number. When sass gets "-25px" rather than -25px it can no longer perform further calculations against the number. 

```css
.example {
  top: 0px; // wrong!
  left: 0;  // right!
  margin-left: "-" + $value / 2; // wrong!
  margin-top: $value * -0.5; // right!
}
```

## BEM

Katalyst use a custom flavour of BEM which essentially boils down to this:  

```
.block--element__modifier {}
```

*Blocks* are traditionally synonmous with Ornament *components*. If you have a component called `header`, the classes belonging to that component should typically start with the component name, `.header`.

*Elements* are typically children of the block. Let's say inside our header component we have some navigation. The class for that navigation might be `.header--navigation`. If there's a contact number in the header, that would get `.header--contact`.

*Modifiers* are, as the name suggests, modifiers of the block. If the header gets sticky as the user scrolls down, we would add the class `.header__sticky` to the block element.   

The elements and modifiers can be mixed and matched as you see fit as long as they make sense.  
`.header--contact--icon` would be a nested child element that needs some styling.   
`.header__sticky--logo` would be a logo that only appears when the header is sticky.  
`.header__sticky__subsite` would be a sticky header that gets a second modifier because it's specific to a subsite.   

If you find yourself adding too many elements to your class, you may need to consider turning one of them in to a top-level component. `.header--navigation--inner--button--icon` might be a little too specific. Each element doesn't necessarily need to represent each HTML element in your document either. You could get away with `.header--navigation--button--icon`, or maybe even `.header--navigation--icon`. 

## Mixins and reuse

* If you need browser prefixes for things, consider turning it in to a utility mixin. These normally live in `/app/assets/stylesheets/ornament/utilities`. 
* If you find yourself using a value more than three times, consider making it a variable at the top of the component file. If it's used over multiple components then it should be moved to the `settings.scss` file.  
* All colours should be defined in `settings.scss`  

## Logical media queries

* You should not be adding styling and then removing them with media queries. Instead try to only add styles by mixing min and max media queries:

```scss
// wrong!
.example { 
  margin-top: 10px;
  @include media-query(800px) {
    margin-top: 0;
  }
}

// right!
.example {
  @include media-query(800px, min) {
    margin-top: 10px;
  }
}
```
