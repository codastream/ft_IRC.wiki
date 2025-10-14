- The documentation relies on a few Doxygen keywords
- Simple functions (getter, setter...) do not require documentation
- Every other function should include at least
  - `@brief`
  - `@return` if is not void
  - `@param` for each param, with details about requirements or expected format
  - `@throw` when throws an Exception
- and possibly
  - `@class`, `@struct`, `@enum` - 
  - `@details`
  - `@param[out]` if it is a pointer or reference being used as a return value
  - `@example`
  - `@if`, `@ifnot`, `@else`, `@elseif`, `@endif`

# Page organization
- grouping
- member groups (ie grouping docs for getters/setters)
- subpaging

# Source

https://www.doxygen.nl/manual/commands.html
https://www.doxygen.nl/manual/grouping.html
https://docs.rosettacommons.org/docs/latest/development_documentation/tutorials/doxygen-tips