Source: [DesignPatterns/Behavioral/Command](https://github.com/boiche/Data-structures/tree/master/DesignPatterns/Behavioral/Command)

The Command design pattern suggests that a request (user input, method calls) may be wrapped in an abstraction (`ICommand`), that could be further managed by centralised unity (`CommandManager`). Command design pattern is mostly used in Undo/Redo actions.

In the following example, basic `IncrementCommand`/`DecrementCommand` are defined to form a pair of opposite commands. Such definition is crucial in order to support the Undo operation. The opposite of `IncrementCommand` is `DecrementCommand` and vice versa. This means that when we Undo an IncrementCommand, we know to create DecrementCommand with the same arguments and execute that command.

The `CommandManager` is the entity that manages all `ICommand`s, including the Undo/Redo storage. Under the hood this is simple Stack that keeps all commands in order of execution. If commands is undone, the stack pops a command, executes it and pushes it to the stack. Simplified, we can say that the most recent command is replaced by its opposite. 

For simplicity, `IIncrementable<T>` is defined to identify what can be operated by `ICommand`.

_NB: This example is overly simplified in order to show the principle of this design pattern. Commands could support delegates, lambda expressions or using reflection to discover their recipient._