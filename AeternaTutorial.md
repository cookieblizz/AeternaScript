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

6. THE ' IF ' COMMAND

The ' if ' command is used to do something when something else happens

Example:

```
AeternaScript:

write("what's 2 plus 2?)
| input[enter answer here(rem[answer])]
| if [answer] = 4
| write("congratulations, it's right!")
```

7. THE ' ELSE ' COMMAND

The ' else ' command is used to do something when the ' is ' command is not true

Example:

```
AeternaScript:

write("what's 2 plus 2?")
| input[enter answer here(rem[answer])]
| if [answer] = 4
| | write("congratulations, it's right!")
| else
| | write("nope, try again!")
```

8. THE ' WAIT ' COMMAND

The ' wait ' command makes another command wait before being executed

Example:

```
AeternaScript:

write[Loading]
wait(3s)
write[loading complete!]
```

9. THE ' LOOP ' COMMAND

The ' loop ' command makes a command execute how many times specified

Example:

```
AeternaScript:

loop(3x)
| write("hello")
```

10. THE ' DELETE ' COMMAND

The ' delete ' command acts as the ' clear ' command from other programming languages

Example:

```
AeternaScript:

write("hi!)
| delete()
write("hello)
```
