Source: [DesignPatterns/Creational/Builder](https://github.com/boiche/Data-structures/tree/master/DesignPatterns/Creational/Builder)

The Builder design pattern suggest that complex object can be constructed step by step (field by field). Provided by reusable interfaces, various objects can be constructed with the same codebase. 

The following example demonstrates adding phone components. The components themselves depend on the model of the phone. Another approach of this design pattern is to decouple each component of the phone and directly pass as an argument the data, required for each component. During Build calls relevant fields of the phone are populated. The final call of `Build()` will return the created object.