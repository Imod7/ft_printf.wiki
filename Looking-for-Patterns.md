#### - For all Argument types (?)
- When argument is a negative number : 
 - UNSET THE flag_SPACE
 - UNSET THE flag_PLUS

_Checked in Test2_

#### - For Octal and Hex :
- UNSET THE flag_SPACE

_Checked in Test19_

#### - For Character :
- UNSET THE flag_SPACE
- UNSET THE flag_PLUS

_Checked in Test10_

#### - For Integer :
- if flag_PLUS > 0 + flag_ZERO > 0
  - print_sign
  - print_padding
  - print_number

_Checked in Test1 and in Test2_

#### - For String :
- if flag_PREC > 0 then we print only the number of characters that are equal to precision

_Checked in Test49_

#### - FOR ARGUMENT ZERO : 
- if flag_MINUS > 0                -> Prints the zero
- if flag_PLUS  > 0                -> Prints the zero
- if NO FLAGS .                    -> Prints the zero
- In all other cases -> Doesn't print the zero
  - Examples
    - if flag_PREC > 0                 -> Doesn't print the zero
    - if flag_PREC > 0 && prec = 0     -> Doesn't print the zero
    - if flag_PREC > 0 && minfw != 0   -> Doesn't print the zero
    - if flag_PREC > 0 && minfw > prec -> Doesn't print the zero

_Checked in Test9, Test21, Test34, Test71_
