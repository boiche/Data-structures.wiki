Source: [DesignPatterns/Creational/Singleton](https://github.com/boiche/Data-structures/tree/master/DesignPatterns/Creational/Singleton)

The Singleton design pattern aims to provide global reference to single instance of object. Basic needs for singleton includes DB Connections (not DbContext), caching instances and configuration management.

The following example demonstrates the thread-safe version of Singleton. The plain object's lock allows single thread to enter the instance creation at a time. If omitted, many thread may see that the current instance is still not created and each of them will try create new instance, resulting in many instances of the same Singleton, violating the concept. 