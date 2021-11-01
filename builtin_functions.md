# 🎤(🎶) to print out: Void

```
🎤🎶 ( "hoge" ) ; // prints "hoge\n"
```

of course, u can colorize like this

> text color

```
🎤🎶 ( "hoge" , 0, 255, 0, 👍 ) ; // prints "hoge" with green color
```

> background color

```
🎤🎶 ( "hoge" , 0, 255, 0, 👎 ) ; // prints "hoge" with green color
```
# 🥚 ( ) to clear the terminal

# 👀 ( type T ) to get input: T

> T can be ```"string", "number" and "boolean"```

```
🍙 _input = 👀 ( "number" ) ;

🎤🎶 ( _input * _input ) ;

```

# 🦀 to type is equal or not

```
🎤🎶 ( 🦀 ( str, str ) ) ; // true
🎤🎶 ( 🦀 ( str, bool ) ) ; // false
```

# 😪 to sleep: Void

```
😪 ( 500 ) ; // wait 0.5s 
```

# 🌹 to return random emojis: String(Emojis)

```
🌹 ( 5 ) ; // random 5 emojis
```

> there is 10 emojis available, which means that somehow we can generates random numbers using this function.

# 📏 to get len of string or array object

```
🍙 test_string = "unchi" ;
📏 ( test_string ) ; // 5
```

# 🥌 to push

> array
```
🍙 str = [ 1, 2, 3 ] ;
🎤🎶 ( 🥌 ( str, 5 ) ) ; // [ 1, 2, 3, 5 ]
```

> string
```
🍙 str = "123" ;
🎤🎶 ( 🥌 ( str, "456" ) ) ; // 123456
```

# 🌛 to rest

```
🍙 arr = [ 1, 2, 3 ] ;
🍙 arr = 🌛 ( arr ) ; // [ 2, 3 ] 
```