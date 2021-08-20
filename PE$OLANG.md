### IF/THEN

The IF/THEN syntax can be used to reduce curly brace clutter, which I've always found annoying

```
$: IF expression0 THEN expression1 { call: args; }
C: if(expression0) { if(expression1) { call(args); } }
```

This is useful for situations where a cheaper, preliminary evaluation is carried out first to avoid wasting time on the full check; e.g. when checking collision against the spherical bounds first and only then running the more expensive point-by-point functions. IF/THEN is also how you reduce the hadouken levels of indentation required by certain dummy blocks of code; like checking if a reference is valid before trying to access it

```
$:
IF isValid(ref) THEN getValue(ref) {
    doSomething:;
}

// --  ---  --  ---  --

C:
if(isValid(ref)) {
    if(getValue(ref)) {
        doSomething();
    }
}
```

You can chain these multiple times, though if going over three you probably should rethink your approach


#


### FOR

The alternative loop syntax FOR\<TYPE\> VAR, [_ARRAY_](START, [_STOP, END_]) is nothing more than a fancy-pants way of writting a C-style for loop; it simply constructs the loop declaration with the arguments provided

```
$: FOR<int> x, (10) { y++; }
C: for(int x=0; x<10; x++) { y++; }
```

Negating _start_ inverts the loop like so;

```
$: FOR<int> x, (-9) { y++; }
C: for(int x=9; x>-1; x--) { y++; }
```

Of course, because I don't CONDONE of writing number of iterations over the actual value to begin at, you'll have to remember: add one for negative, substract one from positive. It's not the worst compromise, eh? c:

For a more readable form, you can specify a _stop_ value

```
$: FOR<int> x, (0, 10) { y++; }
C: for(int x=0; x<10; x++) { y++; }

$: FOR<int> x, (9, -1) { y++; }
C: for(int x=9; x>-1; x--) { y++; }
```

And finally, _step_ does exactly what you think it does! (well, if you've been paying attention... )

```
$: FOR<int> x, (0, 10, 3) { y++; }
C: for(int x=0; x<10; x+=3) { y++; }
```

But why limit yourself to just integers? TYPE and ARRAY have a purpose here:

```
$: FOR<char*> c, buff(0, 10) { *c="$"; }
C: for(char* c=buff+0; c<buff+10; c++) { *c="$"; }
```

What happens here is the loop variable becomes a pointer rather than an index; you then loop through the elements themselves. And just like with a regular loop, you can utilize different values for _start_, _stop_ and _step_ to determine a subsection of the array

Putting all of this together, the syntax can be used to write the exact same old C loops in a less verbose way

#

### X,(=N) NOTATION

Comma by itself means 'another item'; another item followed by a parenthesis means that item must be explained. For that end, there's the following shortcuts:

* `,(=)` first block
* `,(*)` current block
* `,(!)` last block
>
* `,(=N)` first block N times
* `,(*N)` current block N times
* `,(!N)` last block N times
>
* `,(=>N)` N blocks from start
* `,(*>N)` N blocks from current
* `,(!>N)` N blocks from end

So, take the line:

```
iarr4 a v 0,(*3); // {0,0,0,0};
```

That will copy the value specified before the comma three times. But then:

```
iarr4 a 0, 1,(=2); // {0,1,0,0};
```

Will copy the *first* specified value two times. And then:

```
iarr6 a 1,(!4), 0; // {1,0,0,0,0,0}
```

Would copy from the *last*  specified value four times.

A more elaborate example:

```
iarr4 a 25, 335,(*)-7,(*)+18; // {25, 335, 335-7, (335-7)+18};
iarr4 b 25, 335,(*)-7,(=>1)+18; // {25, 335, 335-7, 335+18};
```

#

### $:#;> ESCAPE BLOCKS

The tell-tale sign of a pesolang file as well as it's namesake is the use of these nifty little blocks. They originated out of a necessity for a escape sequence that was unambiguous in respects to it's scope, and also out of a necessity for a sequence one could simply not mess up on accident.

What this necessity entails is that both the opening and closing segments are both different from each other and, most importantly, a combination of two characters one would not use together anywhere else.

Text within the escape block is interpreted differently depending on it's contents. Whitespace is rendered meaningless, and therefore a block like such

```
str s "\
$:                ;>aligned,\
$: ;>unaligned\
";
```

Would give you the string `aligned,unaligned\0`; the escaped blocks are entirely discarded. However,

```
int x 25;
str s "x is $:x as int;>";
```

Spits out `x is 25\0`. The format `var as <type>` is utilized to define the desired repr for our variable; this translation though is not performed until an intermediate call to `SCPX` is made before printing. When the desired effect is for strings to translate any given values at the time of declaration, escape blocks can also be used to hand out such instructions to the interpreter.

```
$:%TRSCPX;>

int x 25;
str s "x is $:x as int;>";

$:/TRSCPX;>
```

Here, the modulo `%` and forward slash `/` operators are used to turn `TRSCPX` on and off: what this does is tell the interpreter that any escape block translations are to be done immediately in-place, rather than *lazily* whenever `CALOUT` is invoked.

This has limitations: the escape sequence is lost, for one, and the values required for the translation must be known **at the time of declaration**. But this also means that any values required for translating the string do not need to be remembered by `LNAMES` if they happen to go out of scope before the string does.

As an added bonus, function calls and goto statements can also be embedded in strings by using escape blocks. This does however mean that an additional load on `LNAMES` for any function pointers and arguments is required for the eventual execution of the commands, so it should be used sparingly.