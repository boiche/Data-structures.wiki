The Composite design pattern suggests that a class hierarcy can be represented as tree-based structure. Composite pattern is applied when a type is composite of more than one instances of an abstraction (mostly an interface).

Current example demonstrates HTML string generation structured with composite _(generation is achieved via Visitor)_.

## Without Composite:
The `<body>` HTML tag cannot hold plain content. It's a composition of all other HTML tags, that describe the content we see. Via `StringBuilder` we may define an enumeration and append content iteratively. Sounds like the Builder pattern, where we can chain calls like `.Append(HTMLTag.Paragraph).Add(HTMLTag.Header1).Build()`. This feels like a solution, but it is not scalable and maintainable. New tags may broke old tags and will violate the Open/Closed principle (we must not modify old tags to make new tags work).

## With Composite:
Via abstraction `HtmlTagBase` we define all elements that can be part of a composition. The `ICollection<IHtmlTag>` holds the composition of current instance, while `Add(IHtmlTag)` and `Remove(IHtmlTag)` manage that composition. Now every group (composition) can be managed as an object. Instead of chaining tags via builder, we can generate the base IHtmlTag of the composition and recursively generate all its elements of `ICollection<IHtmlTag>`. The leaves of this tree-like structure will return single string value. Then on top of this value the parent will add its open/close tags and so on. The final result is a valid HTML stringified document.