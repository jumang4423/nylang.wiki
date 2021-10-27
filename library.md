all libs below are basically importable like this: 
``` 🐽🐽🐽 ( ".nylang/lib/__math__.nyl" ) ; ```


# __rand__.nyl

for make a random numbers

> __rand__random_number ( ) -> number

    return random number between 0 - 9

> __rand__random_num_zero_to_digit ( number ) -> number

    return random number between 0 - given number of digits
    ( if input is 5, range should be 0 - 50000 )

# __math__.nyl

useful math tool

> __math__calc ( string, number, number ) -> number

    generic calculation

> __math__pow ( number, number ) -> number

    pow calc