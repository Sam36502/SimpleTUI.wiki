## Creating A New Screen
To create a new Screen object, call the Screen constructor
with your desired height and width. Screens may not be larger
than 255x255. If anything less than 1x1 or greater than 255x255
is passed, the constructor will throw a `BufferSizeException`.

`Screen scr = new Screen(10, 10);`

## The Buffer
The screen object contains a buffer which is a char
matrix of a fixed size. When the screen is drawn with
`scr.printScreen()` the contents of the buffer are drawn
to the terminal.

## Clearing The Buffer
To clear the buffer you can simple use `scr.clearBuffer()`;

## Filling the buffer from a matrix
To fill some predefined content from the top
left corner of the screen use `scr.setBuffer(matrix)`
This method takes a char matrix and copies it onto
the buffer from the top left corner.

Example:

```
Buffer:
+----+
|XXXX|
|XXXX|
+----+

char[][] mat = {{O, O}, {O, O}};
scr.setBuffer(mat);

Buffer:
+----+
|OOXX|
|OOXX|
+----+
```

## Setting a specific pixel
If you want to set a character at a position in the
buffer, you can use the `scr.setPixel(x, y, character)` method.
This will set the pixel at the given position to the char you
pass as a parameter.

## 