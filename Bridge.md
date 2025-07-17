The Bridge design pattern falls into the structural patterns. Its main purpose is to split large classes into subclasses with loose coupling (decouples them). 
The implemented example demonstrates real-world case where we need to support several payment methods for several payment gateways.
* Credit card (payment method)
* Bank transfer (payment method)
* Stripe (payment gateway)
* PayPal (payment gateway)

If we stick to the naive solution where we tight couple a gateway to support the payment methods, we will end up with 2 separate implementations of credit card and bank transfers for 2 different gateway. In time more gateways and payment methods will be presented, thus more splashy code around.
To decouple the gateway from the payment methods, an abstraction is presented on both sides (`PaymentMethod`, `IPaymentGateway`). When we define the relation between the two abstractions in `PaymentMethod`, we can call this class "Bridge" between all concrete gateways and payment methods. 