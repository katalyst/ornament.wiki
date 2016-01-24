## Syntax, formatting and general standards 

- Only ever style using classes, never ids.  
- Indenting should be two (2) spaces.  
- Sass nesting shouldn't exceed three levels deep. Media Queries are an exception.  
- Each `attribute: value` pair should be on it's own line and separated by one (1) space.
- When grouping selectors, put each selector on it's own line.  
- If browser prefixes are required, consider creating a `utility` mixin to keep all instances of this rule consistent.
- If you find yourself using a value more than three times, consider making it a variable at the top of the component file. If it's used over multiple components then it should be moved to the `settings.scss` file.  
- When applying a dimensional value to something, consider using the `spacing` units in the `settings` file.  
- All colours should be defined in `settings.scss`  
- Only use `!important` as an absolute last call.  

