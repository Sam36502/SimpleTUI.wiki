### `setPrompt(String prompt)`
_Parameters: prompt The new prompt string to be used_\
_Returns: void_\
The setPrompt method sets the string to be displayed when the user
is prompted to enter anything. By default it is set to: `--> `

### `openScanner()`
_Parameters:_\
_Returns: void_\
Opens the input scanner that is used for all input prompts.
This command must be run before any input functions.

### `closeScanner()`
_Parameters:_\
_Returns: void_\
Closes the input scanner that is used for all input prompts if it's open.
This command should be run after no more input is required from the user.

### `isOpened()`
_Parameters:_\
_Returns: boolean Whether the input scanner is open._\
Returns whether the input Scanner is currently opened
or closed.

### `getString()`
_Parameters:_\
_Returns: String The user's input string._\
Prompts the user for a string and returns what the user entered.

### `getBool()`
_Parameters:_\
_Returns: boolean Whether the user entered a "yes" or "y", or not._\
Prompts the user for a boolean with a "(yes/no)" prompt. If the user
enters a "yes" or a "y", then the function returns true. Otherwise the
method returns false.

### `getFile()`
_Parameters:_\
_Returns: File The file object of the file entered._\
Prompts the user for a filename and returns the File object
reference to the specified file, if it exists.

### `getInt()`
_Parameters:_\
_Returns: int The integer the user entered._\
Prompts the user for a number and returns the number entered.
This method also has a built in check to see whether the given
number can be stored in a signed integer. If the input number is
outside the range of a signed integer, the user is informed why
their input was invalid and prompted again.

### `getInt(int min, int max)`
_Parameters: int Minimum allowed value, int Maximum allowed value._\
_Returns: The integer the user entered._\
Prompts the user for an integer in the range specified.
If the user's input is either below the min value or above the
max value, they will be informed that their selection is invalid
and prompted for an integer again.