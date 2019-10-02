#### When "print_integer" function is called :
01. the argument is extracted from va_list
02. function **minfw_vs_precision** is called [ddd](https://github.com/Imod7/ft_printf/wiki/Common-Functions)
03. function **check_plusflag** is called
04. function **check_modifier** is called which checks which modifier we have and typecasts accordingly
05. function **check_negative_num** is called
06. function **number_of_digits** is called and the return value populates variable "len" (*with the length of the integer in chars*)
07. check if the argument is ZERO. If yes, function "check_arg_zero" is called
08. check if minfw(*minimum field width*) < precision. If yes, minfw = precision
09. if FLAG_MINUS is set : 
    - FLAG_ZERO is unset
    - function **int_with_minus** is called
10. if FLAG_MINUS is not set : 
	- **int_otherflag** function is called