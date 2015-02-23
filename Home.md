#Inca

Welcome to the inca wiki!

Inca is a dialect of APL mapped to the ascii character set, conceptually similar to J (although significantly less developed). `inca.c` implements the first version, which was limited to integers. `inca2.c` implements the new version, with support for multiple types, but homogeneous within an object. This document describes inca2 only.

## Data types

Inca presents a tab as a prompt for an expression. An expression can be a single scalar value of integer, floating-point or character type. 

    josh@Z1 ~/inca
    $ ./inca2
            5
    5 
            72.27
    72.270000 
            'A'
    A

An expression can also be a vector of numbers (delimited by space) or characters (enclosed in single-quotes).

            2 3 4 9 181
    2 3 4 9 181 
            'a vector of characters'
    a vector of characters

##Basic Functions

An expression can be a monadic function receiving an expression as input.

            -1 2 3
    -1 -2 -3 
            |-1 2 3
    1 2 3 

Monadic functions include `!` not, `#` shape, `*` sign of, `+` identity, `,` ravel, `-` negate, `;` execute, `<` box, `>` unbox, `@` reverse, `[` floor, `]` ceiling, `_` file, `` ` `` transpose, `{` size, `|` absolute value, `~` iota. 

An expression can be a dyadic function applied to two expressions. Note the "space-concatenated" vectors are consumed _greedily_, even to the left of a function. 

           1 2 3+4 5 6
    5 7 9 
            1 2 3+6 5 4
    7 7 7 

Dyadic functions include `!` not equal, `#` reshape, `$` or, `%` divide, `&` and, `*` times, `+` plus, `,` cat, `-` minus, `.` logarithm, `/` compress, `<` less than, `=` equal, `>` greater than, `@` rotate, `[` minimum, `\` expand, `]` maximum, `^` power, `_` file, `` ` `` transpose, `{` from, `|` modulus, `~` find. 

Certain dyadic functions can be called monadically and will use an implicit "identity element" for the left argument. The type of the identity element matches the type of the right argument. In particular, the power function `^` called monadically yields powers of e if the right argument is type DBL (floating-point double), and yields powers of 2 if the right argument is integer typed. 

##Variable assignment

The value of an expression can be assigned to a variable, an Upper- or lowercase letter. Normally, the result is not printed to the screen. But printing can be forced by prefixing the `+` monadic function.

            a<2 4 6 8
            +b<1 2 3 4
    1 2 3 4 

For assignment, the angle-bracket `<` must immediately follow the variable name. Otherwise the angle-bracket is interpreted as the dyadic function _less than_. 

            a <b
    0 0 0 0 
            b <a
    1 1 1 1 

For larger expressions, evaluation always proceeds right-to-left. That is, `x+y*z^w` <==> `x+(y*(z^w))`. The right argument of a function is the entire expression to the right of it. Unlike J which uses a reverse-stack to actually execute right-to-left, inca proceeds left-to-right and recursively evaluates the remaining string for the right argument before calling a function.

##Operators

A function may also be combined with an operator which alters or employs the function. The result of the combination of function and operator is a derived function. A derived function may itself be combined with operator for higher-level function compositions.

There are monadic operators which produce a monadic derived function: `f/` reduce using f, `f\` scan using f, `f_` apply f along first axis, `f!` not f, and the unusual operator `@` figurative transpose. `.@` identity transpose, `-@` horizontal transpose, `|@` vertical transpose, `\@` y=x transpose, `/@` y=-x transpose, `+@` horz + vert transpose, `>@` horz + y=x transpose, `<@` horz + y=-x transpose.

There are monadic operators which produce a dyadic derived function: `f*` power using f, `f!` not f, `f.` jot-dot function table, and the unusual `=` operator. `==` is the same as `=`, `!=` is the same as `!`, `<=` less than or equal, `>=` greater than or equal.

A special case of `f.` (jot-dot) is `..` dot-dot. Which produces a scaled iota vector.

            0..5
    0 1 2 3 4 5 
            5..0
    5 4 3 2 1 0 
            (-2)..(-12)
    -2 -3 -4 -5 -6 -7 -8 -9 -10 -11 -12 

If you need to do a jot-dot `f.` with logarithm `.`, you'll have to hide it in a user function `(:x.y).`.

There are dyadic operators which produce a dyadic derived function: `f&g` f of g f(g(x,y)), `f.g` f/ (x)g(y) for rows of x (or first axis) and columns of y (or last axis).

A derived function can combine with an operator just as a basic function can. For the monadic-op/dyadic-func `f*` power using f, the star can chain to produce higher _levels_ of powering. (Not sure of the real math terminology for this. _Edit:_ https://en.wikipedia.org/wiki/Hyperoperation)

    ./inca2
            2**3
    8 
            2***3
    16 
            2****3
    65536 
            2*2*2
    8 
            2**2**2
    16 
            2***2***2
    65536 

##Defining user functions

"User" functions can be constructed using colon `:` and consumes the entire remaining expression. If assigning a function to a variable, the angle-bracket may be elided. A function may also be used immediately, without needing to be assigned to a variable, like a lambda, eg. `4(:x+y)5` <==> `4+5`.

The variable `F` is predefined to the factorial function which calls itself recursively `F:;>(y!0){(<'1'),<'y*Fy-1'`. When called, the right argument is available to the function in the _y_ variable. First y is compared to 0. If equal to zero, it extracts the string `'1'` from a box-array of strings and executes that, producing the number 1. If not equal to zero, it extracts the string `'y*Fy-1'` and executes that, which makes the recursive call to F. Iverson's technique of constructing a 2D char array would also work, but using boxes saves the programmer the task of manually padding the strings.

The variable `P` is predefined to the polynomial function `P:+/x*y^~(:+/y=y)x` which contains an unnamed sub-function `(:+/y=y)` to count elements of x (called y within the sub-function since it is the right argument there).

The variable `B` is predefined to the base-decode function, which uses a sub-function W to produce a Weight vector from a rank vector. 

    W:((~+/y=y)<.(~+/y=y))*./y
    B:(W(#y)#x)+.*y

`B` reshapes its left argument to match the shape of the right argument `(#y)#x`, computes the weighting vector `W`, and then finally a dot-product `+.*`. `W` is actually defined with `B` as an unnamed subfunction, so `W` can be reused without affecting `B`.

    2 B 1 0 1 0
    10 
            2 B 1 1 0 0 1 1 0 0
    204 
            5 B 2 3 4 0
    345 
            7 24 60 60 B 0 2 1 18
    7278 

The variable `N` is predefined to the base encode function (for a scalar base, I don't think it works for mixed-radix) `N:x|y%.x^~1+[]/x.y`. x mod ( y division-table ( x power ( iota ( 1 plus ( floor ( max over ( x log y ))))))). x mod y division-table x to-the-power-of iota-of 1 plus floor-of max over x log y. 

The variable `D` is predefined to the character vector of the digits `'0123456789'`. The variable `Z` is predefined to the character vector of the ascii character set `0{Z` -> '\0' ... `255{Z` -> '\377'.

##File I/O

The file function is polymorphic as well as polyadic and sometimes magical. With a character-typed right-argument, it opens a file. If no left-argument (ie. file is called monadically), or the left-argument is 1, the file is opened for reading. If the left-argument is 2, the file is opened for writing. If the left-argument is 3, the file is opened for both reading and writing. In all cases of opening a file, a file *token* object is returned. This object may be stored in a variable and/or used as a file function.

With an integer-typed right-argument, it reads from the file. A left-argument provides a count of items to read (default is 1). If the right-argument is 0, it reads (and counts) characters (bytes). If the right-argument is 1, it reads lines. If the count is specified as 0, it reads the entire file (as a single vector if right-arg is 0, as a space-padded matrix if right-arg is 1).

The file may be written by assigning to it. `_<expr`. Care must be taken when the file token is stored in a variable. If `f<2_'scratch'`, then `(f)<~9` writes iota(9) to the file but `f<~9` re-assigns the variable (discarding and closing the file).

If no named files are opened, writing to `_` writes to stdout and reading from `_` reads from stdin.

    f<  _ 'filename'   } open file for reading 
    f< 1 _ 'filename'   } open file for reading 
    f< 2 _ 'filename'   } open file for writing 
    f< 3 _ 'filename'   } open file for read+write 

         _ 0    } read a char 
       n _ 0    } read n chars 
       0 _ 0    } read entire file as a char vector
         _ 1    } read a line 
       n _ 1    } read n lines 
       0 _ 1    } read entire file as a space-padded char matrix

         _< A   } write (text representation of) object A to file 

Copy a file:

    (2_'teapot2')<0(_'teapot')0

Copy a file, padding lines with space to the width of the longest line:

    (2_'teapot3')<0(_'teapot')1

