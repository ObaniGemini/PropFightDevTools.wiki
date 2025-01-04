The game features a few debugging tools to help you figure what you're doing wrong

### Test tool console

When you run your mods from the PropFightDevTools project, exitting the game will show you the console output of the game. This can be helpful for debugging critical problems (like crashes for example).

### In-game console

Our game provides an in-game console which doesn't display engine errors but permits displaying custom log messages, which can be helpful for testing your mods's behaviours. To show this console, press the **²** key.

The `debug` class holds the functions used for debugging.

- `debug.dbg(s: String)`
    Print the line `s` to the console
- `debug.benchmark(callable: Callable, debug_msg: String)`
    Benchmark the execution time of the function `callable` and print the time after the message `debug_msg`
- `debug.print_msg(s: String)`
    This function prints an error message visible to the user outside of the console.
    **This should be used as little as possible**.
