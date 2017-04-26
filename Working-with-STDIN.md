Processing STDIN in Node JS is notoriously hard to do in a conventional manner. Likewise, it is rather difficult in this implementation of Stacked. If the STDIN is guaranteed to be interactive, `prompt` can be used. Otherwise, one must used an asynchronous method: `online`.

`online` is a function that accepts a callback function, whose arguments are the line of STDIN and the line number. For example, if STDIN holds:

    Hello
    World

Then, the following code:

    { L N :
      L 'Line %N @repr is of length @size' ! out
    } online

would output

    Line 1 'Hello' is of length 5
    Line 2 'World' is of length 5

[Try it online!](https://tio.run/nexus/stacked#@1@t4KPgp2DFpQCk1X0y81IVVP0UHIpSC4oUMosV8tMUclLz0ksyFByKM6tS1RUUFfJLS7hqFfLzcoBq///3SM3JyecKzy/KSQEA "Stacked – TIO Nexus")


A layer of abstraction is provided with the `-n` and `-N` flags. For example, the above can be executed as:

    node stacked.js -Ne "L 'Line %N @repr is of length @size' !"