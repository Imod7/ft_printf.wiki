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

***

#### - WHEN ARGUMENT ZERO : 
- if flag_MINUS > 0                  -> Prints the zero
- if flag_PLUS  > 0                  -> Prints the zero
- if NO FLAGS                        -> Prints the zero
- if flag_MINUS > 0 & precision > 0  -> Prints as many zeros as the precision

- In all other cases -> Doesn't print the zero
  - Examples
    - if flag_PREC > 0                 -> Doesn't print the zero
    - if flag_PREC > 0 && prec = 0     -> Doesn't print the zero
    - if flag_PREC > 0 && minfw != 0   -> Doesn't print the zero
    - if flag_PREC > 0 && minfw > prec -> Doesn't print the zero

_Checked in Test9, Test21, Test34, Test71_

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

#### - WHEN ARGUMENT is NEGATIVE && FLAG MINUS  
OR
#### - WHEN ARGUMENT is NEGATIVE && FLAG ZERO  
- calling function check_negative_num where I increase special_chars ++ because of FLAG MINUS
- print padding is called first where I will substract special_chars
- print sign
- print number

_Checked in Test4, Test35_