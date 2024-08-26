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
## FLAG_FORMATTING.C

### Option Preferences Function

This function begins the process of checking the flag format as well as their arguments. The function checks the full and short options flags and updates the options structure accordingly.

**Parameters**

- `argv`: The command line arguments.
- `options`: The options structure to be updated.

**Return Value**

- Returns `0` if the file format is successfully checked and updated, `-1` otherwise.

```c
int	option_preferences(char **argv, t_options *options)
{
	if (check_file_format(argv, options, ft_strdup(OPTS_FULL), 0) == -1)
		return (-1);
	if (check_file_format(argv, options, ft_strdup(OPTS_SHORT), 1) == -1)
		return (-1);
	return (0);
}

```
***
### Check File Format Function

This function checks each command line argument for a match with a list of flags. It uses the `args_to_opts` function to compare each argument against a list of flags. If an argument does not match any flags, the function returns `-1`. Otherwise, it updates the options structure using binary assignment with `opt_binary_assignment` and processes the argument values with `value_containers`. If any step fails, the function returns `-1`.

**Parameters**

- `argv`: The command line arguments.
- `options`: The options structure to store the converted options.
- `flag`: The flag to be used for conversion.
- `type`: The type of conversion to be performed.

**Return Value**

- Returns `0` if the file format is valid, `-1` otherwise.

```c
int check_file_format(char **argv, t_options *options, char *flag, int type)
{
    int i;
    int ato_ret;

    i = 1;
    while (argv[i])
    {
        ato_ret = args_to_opts(argv[i], ft_strdup(flag), type);
        if (ato_ret == -2)
            return (-1);
        else
        {
            if (opt_binary_assignment(ato_ret, options) == -1)
                return (-1);
            if (value_containers(ato_ret, options, argv[i + 1], argv[i]) == -1)
                return (-1);
        }
        i++;
    }
    return (0);
}
```
***

### Args to Opts Function

This function converts a string to an option index based on a given flag and type. It splits the flag into options using a comma as a delimiter and compares each option with the given string. If a match is found, the function returns the index of the option. If the string is not a number and starts with a `(-)`, an error message is printed and `-2` is returned. If no match is found, `-1` is returned.

**Parameters**

- `str`: The string to be converted to an option index.
- `flag`: The flag used to split into options.
- `type`: The type of the flag.

**Return Value**

- Returns the index of the option if a match is found.
- Returns `-2` if the string is a non-valid flag.
- Returns `-1` if no match is found.

```c
int args_to_opts(char *str, char *flag, int type)
{
    char    **opts;
    int     i;

    opts = ft_split(flag, ',');
    i = 0;
    while (opts[i])
    {
        if (ft_strcmp(opts[i], str) == 0)
            return (i);
        i++;
    }
    if (is_number(str) == 1)
    {
        if ((type == 0 && str[0] == '-' && str[1] == '-' )
            || (type == 1 && str[0] == '-' && str[1] != '-'))
        {
            ft_dprintf(2, "%s '%s'\n", ERR_INVALID_OPT, str);
            return (-2);
        }
    }
    return (-1);
}
```
***

### Opt Binary Assignment Function

This function assigns a binary value to an option flag in the provided `t_options` structure. It checks if the value is less than `0` and returns `0` if true. It also checks if the flag is already set and returns `-1` if true, printing an error message. If the flag is not set, it sets the flag and returns `0`.

**Parameters**

- `value`: The binary position index to assign (1) to the flag.
- `options`: Pointer to the `t_options` structure.

**Return Value**

- Returns `0` if the flag was successfully set.
- Returns `-1` if the flag is already set.

```c
int opt_binary_assignment(int value, t_options *options)
{
    if (value < 0)
        return (0);
    if (options->opts_flags & (1 << value))
    {
        ft_dprintf(2, "%s\n", ERR_DOUBLE_OPT);
        return (-1);
    }
    options->opts_flags |= (1 << value);
    return (0);
}
```
***
