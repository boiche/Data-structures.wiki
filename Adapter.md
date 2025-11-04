Source: [DesignPatterns/Structural/Adapter](https://github.com/boiche/Data-structures/tree/master/DesignPatterns/Structural/Adapter)

The Adapter design pattern provides a 'translation' (adaptation) between two incompatible interfaces. Its idea is to wrap the two interfaces and transform data/method calls from one to recognizable format to the other. Most common for SQL adapters (SQLClient, PostgreClient). Those clients aim to translate C# method calls to SQL stataments supported by the database provider.

The following example demonstrates adaption between data structures and the `Random` class adapted to work with many numeric types.