1. THE ' WRITE ' COMMAND

The ' write ' command makes AeternaScript write something, like the ' print ' command from python/lua

Example: 

```
AeternaScript:

write("hello")
```

2. THE ' CLICKABLE ' COMMAND

The ' clickable ' command makes a text become a button

Example:

```
AeternaScript:

clickable[write("hello)]
```

3. THE ' EXECUTE ' COMMAND

The ' execute ' command executes something after a button is pressed

Example:

```
AeternaScript:

clickable[write("hello)]
| execute[write("hi, how are you?")]
```

4. THE ' REM ' COMMAND

The ' rem ' command makes code remember something, it works like the ' var ' command

Example:

```
AeternaScript.

rem[name]
```

5. THE ' INPUT ' COMMAND

The ' input ' command makes you write something

Example:

```
AeternaScript:

input[what's your name?(rem[name])]
```
