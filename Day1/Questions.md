## Q1. You are designing a BankAccount class with fields of accountNumber, balance,and accountHolderName.

### a. Should balance be public or not? Justify.

The balance should be private field because it is a sensitive information for a account and we cannot expose a sensitive information directly. So we should make it private instead of public to prevent any other class overwriting the balance.

### b. How would you control deposits and withdrawals using methods?

Since we are making balance as private so they could be accessed only through the methods of BankAccount. So we will be creating deposits and withdraws methods. So deposit method will take the amount as argument and will add it to current balance. While the withdraw method will subtract the amount from the balance.

### c. How does encapsulation help enforce banking rules?

Here, encapsulation is playing a very important as we are ensuring the data security by making the field private and accessing it only through the methods of the BankAccount class. So it protects the BankAccount data from overriding by the other classes directly.

## Q2. A withdrawal fails due to insufficient balance.

### a. Would you use a checked or unchecked exception?

I will use a unchecked exception as it is occuring at the runtime and at compile time there is no chance of it occuring. It is occuring due to user entering the amount greater amount than the current. So using a unchecked exception would be the right choice.

### b. Why is exception handling critical?

Exception handling is crucial if we just throw the exception the application will terminate which we don't want. We want to tell user just that he is withdrawig more amount than the available balance so raising exception and then it handling would be the correct way.

### c. How would a custom exception improve code clarity?

See using a custom exception we can create our own exception with name that suits to our business logic. This results in the more clarity instead of using simple exception or runtime exception classes.

## Q3. An e-commerce system supports PhysicalProduct and DigitalProduct.

### a. What common behaviors would you abstract?

The common behaviors that i would make abstract is the mode of delivery. Incase of digital products the mode of delivery is usually through emails while in the case of physical product the mode of delivery is physical where a delivery partner will deliver the product to the customer.

### b. Would you use an abstract class or interface?

Here i would use abstract class instead of interface. There are many behaviors have common implementation like the payment method etc. So instead of implementing the payment method in every class I would create a abstract class where I would create this payment method and other common things as non-abstract method and uncommon things like mode of delivery as abstract.

## Q4. What is polymorphism in Java?

Polymorphism means having different forms. In real life, water is a perfect example of polymorphism. It exist in many forms like vapors,ice etc.

### a. Explain compile-time vs runtime polymorphism.

In Compile time polymorphism, it is decided at the compile time which form is to be used.

e.g. Method overloading -> In method overloading we have methods with same name but different arguments. So at compile time, based on the type of the arguments the method is called.

In Runtime Polymorphism, it is decided at the runtime which form is to be used.

e.g. Method overriding -> In method overiding, the child class method is overriding the parent class method. And if we used the parent class refernce to access the methods. Then which method is called it would be based on the type object that the parent class refernce is pointing.

### b. Which one is achieved using method overriding?

Runtime polymorphism is achieved using method overriding as the objects are created at the runtime. So the type of method to be called is also decided at runtime.

### c. Why is runtime polymorphism important in real applications?

See runtime polymorphism is very important in real applications. Beacuse in real applications we have classes implementing so many interfaces. But when we are working with object we may require only the functionalities that are present in the specific interface. So instead of using the class reference we use interface reference so that it would give us access to only those methods which are required for our business logic and make the code more clearer.
