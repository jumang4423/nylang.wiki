## 💨 to return: Return Expression
```
💨 "cat"
```

## 🏨 to make a new closure expression: Closure Expression
```
🏨 ( A , B ) { } ;
```

## 🍙 to make a variable and assign in environment: Void
```
🍙 cat = "cat" ;
```

## 🐶 to conditional check: If Expression

```
🐶 ( 👍 == 👍 ) { } 😱 { } ; 
```

this also returns something

```
🍙 a = 🐶 ( 👍 == 👍 ) { 💨 "ass" } ; 
```

## 👽 to get type

```
🎤🎶 ( 👽 "test" ) ; // string
🎤🎶 ( 👽 "test" == 👽 "test" ) ; // true
```

## 🌸 to loop: Void

usage 1: with a loop number

```
// ident ( closure, number )

🌸 ( 
    🏨 ( ) { // function
        // statement
    } , 
    100 // loop number
)
```

usage 2: without loop number but the function returns boolean

```
// ident ( closure )

🍙 cnt = 0 ;

🌸 ( 
    🏨 ( ) { // function
        🍙 cnt = cnt + 1 ;
        💨 cnt != 100 // loop till the function returns false
    }
)
```

## ```🐽🐽🐽 ( "<filename>.nyl" ) ;``` to import namespaced functions to the file

```
🐽🐽🐽 ( ".nylang/demo/__test__.nyl" ) ;

__test__say_hello ( ) ; // imported!
```

## ```🍄🍄 ( "comment" ) ;``` to comment out