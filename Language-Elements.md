# The Item

Every item of every stack in Vitsy, at its base level, is represented as a signed double-precise 64-bit floating point. There are no conversions of type whatsoever<sup>1</sup>.

# The Stack

Each stack is defined by `ArrayList<Double>`. Every stack starts with 0 items and can only be added from by pushing to the stack. 

Every stack is top-access only - all functions are relative to the top item unless you manipulate the stack to change that.

# The Stack Stack



<sup>1</sup> You may output as a different type, however, using `O` (outputting `(char) floor(top)`) vs. `N`. The output number's precision and magnitude also determines what kind of output it has.