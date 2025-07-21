Welcome to the why wiki!

"why" is an esolang I started creating 8th July 2025 out of boredom

It's in a very early verson, so don't expect much as of yet :P

I was so preoccupied with wheter I could that I didn't stop to consider wheter I should and started making this in C

WHY is stack based because why not ¯\\\_(ツ)\_/¯

Here's the current dictionary:

(Note: if the stack is ... x y z then functions are applied like f(z, y, x, ...) because it's easier to implement)

|Symbol|Meaning|
|---|---|
|`P`|Print string|
|`p`|Print number|
|`g`|Get number|
|`#n#`|Push number n to the stack|
|`"s"`|Push string s to the stack|
|`'`|Convert integer on top to char|
|`<, =, >`|Comparison|
|`+, -, *, /, %`|Arithmetic operations|
|`(...)`|For loop (run as many as the top of the stack)|
|`[...]`|While loop (while (pop(&st))|
|`^`|Swap top 2 of stack|
|`;`|Move top 3rd to top|
|`&, \|, !`|Logical operators|
|`F`|Float mode toggle|
|`S...s`|New subroutine running `...`|
|`Q`|Run subroutine with number `pop()` (0-indexed)|
|`?`|Get number of `char`s on stack|
|`n`|Get number of `long long`s on stack|
|`:x:`|Push double x to stack|
|`~`|Arbitrary stack shuffle|
|`q`|Discard top|
|`$`|Dupe top|


The stack holds 4096 integers\* by default.

If given no arguments, it will go into REPL mode, and you will see the following prompt
```
kwhy>
```
Here, `kwhy` stands for (K)ıvanç's Dialect of (WHY).

If given one argument, the argument is taken to be a path and the program runs that file.

If given two arguments, the first arguments is a path and the second the stack size in integers.
***

\*integers: `long long`s