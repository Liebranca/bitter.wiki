### ARG,(=) NOTATION

Determines 'any number of args' or `,(=N)` where `N` is maximum number. `,(=)` by itself is either ptr to first arg or `NULL`

#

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