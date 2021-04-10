* VARCHAR:
  * This is a dimension. You shouldn't be doing math on any of it.
* Length 500:
  * This is a dimension. You shouldn't be storing multi-paragraph essays in it - how on earth would you even use those as headers in a report?
* But why _500_?
  * I had to pick something, right?
* I want to put Datetime values into my dimension.
  * That's what a date dimension is for. Put the key in your fact, and join to that.
