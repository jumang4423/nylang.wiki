all libs below are basically importable like this: 
``` 🐽🐽🐽 ( ".nylang/lib/__math__.nyl" ) ; ```

# __array__.nyl

for operating array object

> __array__assign ( array: array, index: number, value: number ) -> array

    do ```array [ index ] = value ;```

> __array__sum ( array: array ) -> number

    return sum number of array

> __array__forEach ( array: array, closure: closure obj ) -> void

    closure gets two value, ```value and index of the array```

    forEach function like this:

    ```
    🍙 arr = [ 1, 2, 3 ] ;
    
    🍙 closure = 🏨 ( x, i ) { 
        🎤 ( x ) ;   
    } ;
    
    __array__forEach ( arr, closure ) ; // prints 123
    ```

> __array__map ( array: array, closure: closure obj ) -> array

    return mapped array

> __array__map__allc_array ( arr: array, size: number, value: number ): array

    make empty 2 dimentional array: arr

> __array__sort ( array: array<number> ) -> array

    simply sort array, ***supa dupa*** slow as hell

# __rand__.nyl

for make a random numbers

> __rand__random_number ( ) -> number

    return random number between 0 - 9

> __rand__random_num_zero_to_specified_number ( max_number: number ) -> number

    return random number between 0 - given number
    ( if input is 255, range should be 0 - 255 )

# __math__.nyl

useful math tool

> __math__calc ( operation: string, left: number, right: number ) -> number

    generic calculation

> __math__pow ( base: number, expo: number ) -> number

    pow calc

> __math__log ( base: number, value: number ) -> number

    log calc

> __math__max ( left: number, right: number ) -> number

    return larger number

> __math__min ( left: number, right: number ) -> number

    return smaller number