### IF/THEN

The IF/THEN syntax can be used to reduce curly brace clutter, which I've always found annoying.

```
$: IF expression0 THEN expression1 { call: args; }
C: if(expression0) { if(expression1) { call(args); } }
```

This is useful for situations where a cheaper, preliminary evaluation is carried out first to avoid wasting time on the full check; e.g. when checking collision against the spherical bounds first and only then running the more expensive point-by-point functions. IF/THEN is also how you reduce the hadouken levels of indentation required by certain dummy blocks of code; like checking if a reference is valid before trying to access it.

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

You can chain these multiple times, though if going over three you probably should rethink your approach.