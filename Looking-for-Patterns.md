#### - FOR ALL SPECIFIERS (?)
- When argument is a negative number : 
 - UNSET THE flag_SPACE
 - UNSET THE flag_PLUS

_Checked in Test2_

***

#### - FOR SPECIFIERS OCTAL & HEX :
- UNSET THE flag_SPACE

_Checked in Test19_

***

#### - FOR SPECIFIER CHARACTER :
- UNSET THE flag_SPACE
- UNSET THE flag_PLUS

_Checked in Test10_

***

#### - FOR SPECIFIER INTEGER :
- if flag_PLUS > 0 + flag_ZERO > 0
  - print_sign
  - print_padding
  - print_number

_Checked in Test1 and in Test2_

***

#### - FOR SPECIFIER STRING :
- if flag_PREC > 0 then we print only the number of characters that are equal to precision

_Checked in Test49_

- if flag_PREC > 0 && precision = 0 or missing -> the string is not printed but the padding (if specified) yes

_Checked in Test93_

***

#### - FOR SPECIFIER STRING & string = NULL :
- 

_Checked in Test49, Test99, Test100_

***

#### - WHEN ARGUMENT ZERO :
 
#### PRINTS the zero : 
- if flag PLUS is ON      -> prints the plus sign and a zero   (_Test21 (3rd example)_)
- if NO FLAGS             -> prints a zero (_Test21 (4th example), Test 34 (2nd example)_)
- if flag ZERO is ON && minfw > precision   -> prints as many zeros as the precision BUT width == min_fw (_Test21 (4th example)_)
- if flag_PLUS is ON && minfw < precision   -> prints as many zeros as the precision without counting the PLUS (_Test34 (last example)_)
- if flag_MINUS is ON                       -> prints a zero (_Test71_)

#### DOESN'T print the zero :
  - if flag_PREC is ON                       -> Test9 (1st example)
  - if flag_PREC is ON && precision = 0      -> Test9 (2nd example)
  - if flag_PREC is ON && minfw > precision  -> Test9 (3rd example)
  - if specifier U (unsigned) && MINUS       -> Test84

_Checked in Test9, Test21, Test34, Test71_

#### Prints/Doesnt print the sign :
- If its x -> it doesnt print the sign 0x
- If its p -> it prints the sign 0x

_Checked in Test33, Test54, Test87, Test91_

#### Functionality :
- The pad_len is set in function 'check_arg_zero' (not in print_padding as it is normally)
  - There it checks if min_fw > precision && (FLAG_ZERO or HT)  
    -> pad_len = min_fw - len_digits -> (because it prints the zero)
   
    _Checked in Test2, Test85_

  - If min_fw > precision && NOT (FLAG_ZERO or HT) 
    -> pad_len = min_fw - precision -> (because it doesn't print the zero)

    _Checked in Test9, Test54, Test56, Test74, Test86_
   
  - If min_fw > precision && MODIFIER p
    -> pad_len = min_fw - special_chars - len -> (because it prints the 0x and the zero)

    _Checked in Test91_


_Checked in Test9, Test54, Test56, Test72_

#### IF FLAG ZERO is ON :
- First prints the pad_len
- then it prints the number (function print_number_int) -> it enters in the first if and prints the zero


***

#### - WHEN PRECISION > MIN_FIELD_WIDTH : 
- Prints as many as the PRECISION indicates (so it prints number and the rest zeros)
BUT
- if the padding is printed first and then the number I need to know somehow that the precision/width is kept for after when I will print the number

_Checked in Test34_

***

#### - When PRECISION > ARG_LEN && PRECISION < MIN_FW : 
- print space (_flag is present in Test40_)
- I update variables special_chars (function minfw_vs_precision) that way if padding is printed first then it will substract the special_chars
- Fill the difference (precision - len) with zeros
- print the number
- print pad_len
- Total width = min_fw

_Checked in Test20, Test21 (2nd example), Test40_

#### - When PRECISION > ARG_LEN && PRECISION > MIN_FW : 
- print pad_len
- print the number
- Total width = precision

_Checked in Test21 (1st example)_

***

#### - WHEN ARGUMENT is NEGATIVE : 
- calling function check_negative_num - no increase of special chars
- print sign
- print number
- print padding

_Checked in Test36_

***

#### - WHEN ARGUMENT is NEGATIVE && minfw > precision  
- pad_len = min_fw - special_chars - len_digits (_Test4, Test5_)

#### - WHEN ARGUMENT is NEGATIVE && minfw == precision  
- pad_len = min_fw - len_digits (_Test73_)

_Checked in Test4, Test5, Test6, Test35, Test73_

***

#### - WHEN FLAG SPACE  
- if Padding is NOT printed -> Print the space
- if Padding is printed first -> Don't print the space 

_Checked in Test4, Test8, Test40, Test63_

***

#### - WHEN HASHTAG && OCTAL && minfw >= precision or minfw < precision && precision < len_digits : 
- function minfw_vs_precision where : ( this function DOESN'T AFFECT this case )
  - diff = precision - len
  - if precision > len && minfw > precision : special_chars += diff
- function print_order where : 
  - if HT and octal and minfw >= precision -> special_chars++
  - print padding
  - print sign
- function unsign_checkht where : 
  - if HT and octal && prec < len -> prints a ZERO, total++ and special++
- function print_number where : 
  - if minfw >= precision && precision > len -> function length_precision_diff
  - total += len
  - function putnbr_octal

_Checked in Test18 (2nd), Test19 (2nd), Test85, Test165_

***

#### - WHEN HASHTAG && OCTAL && minfw > precision && precision > len_digits : 
- function minfw_vs_precision where : 
  - diff = precision - len
  - if precision > len && minfw > precision : special_chars += diff
- function print_order where : 
  - if HT and octal and minfw > precision -> special_chars++
  - print padding
  - print sign
- function unsign_checkht where : (DOESTN AFFECT this case)
  - if HT and octal && prec < len -> DOESNT print a ZERO, total++ and special++
- function print_number where : 
  - if minfw > precision && precision > len -> function length_precision_diff
  - total += len
  - function putnbr_octal

_Checked in Test80_

***

#### - WHEN HASHTAG && OCTAL && minfw < precision :   
- function print_order where : 
  - if HT and octal and minfw < precision -> SO special_chars NOT INCREASED
  - print padding
  - print sign
- function unsign_checkht where : 
  - if HT and octal and minfw < precision -> SO total and special NOT INCREASED
- function print_number

_Checked in Test77_

***

#### - WHEN HASHTAG && OCTAL && minfw > precision && MINUS FLAG :   
- function unsign_checkht where : 
  - if HT and octal -> total++ 
- function unsig_minus where : 
  - NO if octal and ht -> special_chars++ NO
  - print_number
  - print_inverse (print_sign, print_padding)

_Checked in Test18 (4th), Test19 (3rd)_

***

#### - WHEN HASHTAG && HEX && minfw > precision :   
- function unsign_checkht where : 
  - if minfw > precision -> special_chars += 2 so it prints the correct pad_len in print_padding

also added in print_order where : 
  - if minfw > precision -> special_chars += 2 so it prints the correct pad_len in print_padding

_Checked in Test26, Test30, Test76_

***

#### - WHEN HASHTAG && HEX && minfw < precision :   
- function unsign_checkht where : 
  - if minfw > precision -> special_chars NOT INCREMENTED

also added in print_order where : 
  - if minfw > precision -> special_chars NOT INCREMENTED

_Checked in Test78_

***

#### - WHEN HASHTAG && POINTER :   
- function unsign_checkht where : 
  - if minfw > precision && argtype != p -> special_chars NOT INCREMENTED

_Checked in Test37, Test38_

