# COMMAND-LINE ARGUMENT PARSING
## BRIEF DESCRIPTION
This section of this project is dedicated to handling arguments given by the user from the command line.
The users calls the program using "./minirt" followed by an arbitrary number of non repeating flags with possible
arguments as well as one scene file in the ".rt" format, which describes the contents of the scene. All arguments can
be called in any given order.
## FLAG PARSING
Flag parsing is done in a highly modular way. A Flag is created in the header by defining it's FULL and SHORT string as
well as their data type (e.g. --save, -s, "STRING"). A data type can also have an '*', which signifies an optional argument.
A data type can be either "NULL"(takes no arguments), "STRING", "FLOAT", "VECTOR" (all with optional argument setting).


***

## Option Preferences Function

This function begins the process of checking the flag format as well as their arguments. The function checks the full and short options flags and updates the options structure accordingly.

### Parameters

- `argv`: The command line arguments.
- `options`: The options structure to be updated.

### Return Value

- Returns `0` if the file format is successfully checked and updated, `-1` otherwise.

### Code

```c
/**
 * @brief Option preferences function.
 *
 * This function begins the process of checking the flag format
 * as well as their arguments. The function checks the full and short
 * options flags and updates the options structure accordingly.
 *
 * @param argv The command line arguments.
 * @param options The options structure to be updated.
 * @return 0 if the file format is successfully checked and updated,
 * -1 otherwise.
 */
int	option_preferences(char **argv, t_options *options)
{
	if (check_file_format(argv, options, ft_strdup(OPTS_FULL), 0) == -1)
		return (-1);
	if (check_file_format(argv, options, ft_strdup(OPTS_SHORT), 1) == -1)
		return (-1);
	return (0);
}