*This project has been created as part of the 42 curriculum by ashima.*

# ft_printf

`ft_printf` is a custom implementation of the well-known `printf()` function from the C standard library.  
The goal of this project is to understand variadic functions, improve code organization, and handle formatted output manually.

---

## Description

The project recreates the behavior of the standard `printf()` function with a subset of its format specifiers.  
It builds a static library `libftprintf.a`, which can then be used in other C programs or added to your `libft`.

### Supported conversions

 Specifier   | Description
-------------|--------------
 `%c` 		 | Print a single character
 `%s` 		 | Print a string
 `%p` 		 | Print a pointer address (`(nil)` if NULL)
 `%d` / `%i` | Print a signed integer (base 10)
 `%u` 		 | Print an unsigned integer (base 10)
 `%x` 		 | Print a number in lowercase hexadecimal
 `%X` 		 | Print a number in uppercase hexadecimal
 `%%` 		 | Print a literal percent sign

---

## Compilation & Usage

### Build the library
The compilation uses the flags -Wall -Wextra -Werror. To build the library, run:
```bash
make
```

---

### Running example:
Create the following main.c file to test the output:
```c
#include "ft_printf.h"
#include <stdio.h>

int main(void)
{
	ft_printf("FT_PRINTF OUTPUT: Char: %c | String: %s | Int: %d | Hex: %x | Ptr: %p | Percent: %%\n",
		'A', "Hello", -42, 255, (void *)0x1234);
	printf("PRINTF OUTPUT: Char: %c | String: %s | Int: %d | Hex: %x | Ptr: %p | Percent: %%\n",
		'A', "Hello", -42, 255, (void *)0x1234);
	return (0);
}
```
This example will give the same output for both functions:
```yaml
FT_PRINTF OUTPUT: Char: A | String: Hello | Int: -42 | Hex: ff | Ptr: 0x1234 | Percent: %
PRINTF OUTPUT: Char: A | String: Hello | Int: -42 | Hex: ff | Ptr: 0x1234 | Percent: %
```

---

### Project structure
```yaml
ft_printf/
├── ft_printf.c
├── ft_printf_utils.c
├── ft_printf_numbers.c
├── ft_printf_hex.c
├── ft_printf.h
├── Makefile
└── libft/
    ├── Makefile
    ├── libft.h
    └── *.c
```

---

### Algorithm overview
The function ft_printf() iterates through the format string.
When a % is encountered, it identifies the conversion specifier and calls the appropriate helper function.
Each helper prints its value and returns the number of characters written.
The total count is accumulated and returned, just like the original printf().

A simplified flow:
```yaml
ft_printf()
 └── ft_format()
      ├── ft_print_char()
      ├── ft_print_str()
      ├── ft_print_ptr()
      ├── ft_print_nbr()
      ├── ft_print_unsigned()
      ├── ft_print_hex()
      └── ft_print_percent()
```
No data structures were used, only C types and basic recursion for hexadecimal printing

---

## Resources
- GNU `printf()` invocation documentation
- W3 Schools `printf()` manual
- `printf(3)` man page

### AI usage
AI was used for conceptual explanations, discussion about logic and for help during tests

---