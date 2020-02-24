Writing components involves describing how the UI it represents looks like.

In the previous version of this package or other libraries like React, this is done by writing HTML code where some Go or JavaScript is injected in the middle.

While it works very well with React/JSX, the previous version was using templated HTML strings, which prevents the use of HTML linter, formatter or editor auto-complete. The result was that it is very easy to make mistakes when writing HTML.

APP now uses only Go to describe a GUI, by providing functions and interfaces based on HTML elements.
