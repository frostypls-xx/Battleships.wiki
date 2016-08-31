## Style Guide

For this project, we will be using a _modified_ version of the [Mono Coding Guidelines](http://www.mono-project.com/community/contributing/coding-guidelines/#style-guidelines). Mono is great, but they do a few things I disagree with. Except where _directly specified_ all code formatting will use the Mono Guidelines.

Exceptions:

### To Use Braces or Not to Use Braces

Mono:
>Avoid using unnecessary open/close braces, vertical space is usually limited:
>
>good:
>
>    `if (a)
>
>        code ();`
>
>bad:
>
>    `if (a) {
>
>        code ();
>
>    }`

For this project, we _will_ use unnecessary open/close braces. One line if statements are quicker to write, but much less common. This makes it less likely that people are used to reading them, and will be less easy to understand as a result. They are also traps. 

    if (a)
        code ();

and

    if (a);
        code ();

Are virtually indistinguishable visually. The second block will always execute the code (); statement as the if (a); statement is terminated immediately. This is tricky to debug, and is easily avoided with brackets.

