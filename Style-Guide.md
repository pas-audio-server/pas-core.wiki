Please conform to the following style:

# Use of goto

We're all big folk now. We can run rather than walk.

Exactly one label may be used per function or method. Its value, if used, shall be "bottom." It may be used for "alarm exits" only in place of exceptions when the power of exceptions is not needed.

As per _Dijkstra_ in "goto Considered Harmful"
> The remark about the undesirability of the go to statement is far from new. I remember having read the explicit recommendation to restrict the use of the go to statement to alarm exits, but I have not been able to trace it; presumably, it has been made by C. A. R. Hoare. In [1, Sec. 3.2.1.] Wirth and Hoare together make a remark in the same direction in motivating the case construction: "Like the conditional, it mirrors the dynamic structure of a program more clearly than go to statements and switches, and it eliminates the need for introducing a large number of labels in the program."

> In [2] Guiseppe Jacopini seems to have proved the (logical) superfluousness of the go to statement. The exercise to translate an arbitrary flow diagram more or less mechanically into a jump-less one, however, is not to be recommended. Then the resulting flow diagram cannot be expected to be more transparent than the original one.

# Points of return / function exits

Should be kept to one. At the bottom. See "Use of goto."

# Indenting

Tab stops set at 4. **No Exceptions**

# Braces

Whoever adds to a source file must adhere to the bracing style already present in that file.

The preferred style is the brace-on-newline style:

    if (bool)
    {
    }
    else
    {
    }

    while (bool)
    {
    }

# Function declarations, commas and references / pointers

    type NameOfFunction(type arg1, type * arg2, type & arg3)

# Variable and function naming

Nothing extraordinary here.

Functions begin with caps. Variables don't. 

Functions are camel backed. **No exceptions.**

Variables should be words_split_with_underscores. However, if you're the first author of a file you can choose a different style. Second or later contributors **must** follow the variable naming style found in the file.

Constants ought to be ALL CAPS but not always. If they are shared between functions or methods, they should be ALL CAPS.



# end of document