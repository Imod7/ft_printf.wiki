Welcome to the ft_printf wiki!

## function 'print_sign'
- checks if FLAG_NEGAT is ON (which means that the argument is negative)
- checks if FLAG_PLUS is ON
- checks if FLAG_SPACE is ON

#### if FLAG_NEGAT is ON 
- we unset the FLAG_SPACE and the FLAG_PLUS
- we print the '-'
- increment the variable total_chars_printed
- increment the variable special_chars_printed ONLY if minfw > precision and precision > 0

#### if FLAG_PLUS is ON 
- we print the '+'
- increment the variable special_chars_printed
- increment the variable total_chars_printed

#### if FLAG_SPACE is ON 
- we print the ' '
- increment the variable special_chars_printed
- increment the variable total_chars_printed