## Creating A New Screen
To create a new Screen object, call the Screen constructor
with your desired height and width. Screens may not be larger
than 255x255. If anything less than 1x1 or greater than 255x255
is passed, the constructor will throw a `BufferSizeException`.

`Screen scr = new Screen(10, 10);`

## Clearing The Buffer
To clear the buffer you can simple use `scr.clearBuffer()`;