A **Design Pattern** is a general reusable solution to commonly occurring software problems. Design Patterns are just a blueprint for a solution, it is not a finished specification that can be transformed directly into code. 

Design Pattern benefits are 
* Produce high-level solutions for a software problem
* Ignore the code implementation details
* Write understandable, testable, and maintainable solutions 

**Maintainability** is one of the most important benefits 

![](https://github.com/ablealias/MVC/blob/master/dp_types.png)
# Creational 
This type deals with object creation and initialization. This pattern gives the program more flexibility including which objects need to be created for a given case. 
### Factory Method Pattern
Define an interface for creating an object, but let subclasses decide which class to instantiate. This lets a class defer instantiation to subclasses. So, what is that means? Allow programmers to request objects and have the correct type created behind the scene and returned. Factory Method design pattern defines a separate operation (_factory method_) for creating an object. In other words, create an object by calling a _factory method_. Factory Method pattern basically work as shown below,
![](https://github.com/ablealias/MVC/blob/master/factory%20method%20implementation%20-%20uml%20class%20diagram.gif)
Let's see some sample code, this code would show how to implement a factory method pattern. This demo code returns credit card account balance for two different credit union objects depends on the credit card number we passed. So, I have two credit union objects, for example, Citi Bank and National Bank objects. So, we need a factory method to create an object depends on the credit card number we passed. 

The first thing, we need to create a contract (an abstract class) for Credit Accounts, so go ahead and create,
````
// the Product interface in the above UML diagram
public abstract class ICreditAccount
{
    public decimal Balance { get; set; }
}
````
Following that, we need to create the Concrete classes for the Citi Bank and National Bank that implements the _ICreditAccount_ contract, so go ahead and create,
````
// the ConcreteProduct in the above UML diagram
public class CitiCreditAccnt : ICreditAccount
{
   public CitiCreditAccnt()
   {
       Balance = 5000;
   }
}

public class NationalCreditAccnt : ICreditAccount
{
   public NationalCreditAccnt()
   {
       Balance =2000;
   }
}
````
Next, we need to create the _creator_ factory interface, called _ICreditUnionFactory_ have a method signature which returns a type of _ICreditAccount_ for an operation called _GetCreditAccount_, let's go and create,
````
// Factory creator in the UML diagram
interface ICreditUnionFactory
{
    ICreditAccount GetCreditAccount(string accntNo);
}
````
Next, we need to create the Concrete creator factory class, which is called _CreditAccntFactory_ and it implements _ICreditUnionFactory_. and this is a significant part of the factory method because it contains the logic that determines what type is going to be sent back. Let's go and create,
````
// ConcreteFactory in the UML diagram
public class CreditAccntFactory : ICreditUnionFactory
{
    public ICreditAccount GetCreditAccount(string accntNo)
    {
        if(accntNo.Contains("CITI"))
        {
            return new CitiCreditAccnt();
        }
        else if(accntNo.Contains("NATIONAL")
        {
            return new NationalCreditAccnt();
        }
        else
           throw new ArgumentException("Invalid Credit Card");
    }
}
````
Next to the final thing, how the client instantiates the objects, let's see,
````
var factory = new CreditAccntFactory as ICreditUnionFactory;
var citiCredit = factory.GetCreditAccount("CITI-1235-567");
var nationalCredit = factory.GetCreditAccount("NATIONAL-1235-567");
Console.WriteLine($"Citi Credit Balance is ${citiCredit.Balance} \n National Credit Balance is ${nationalCredit.Balance}";
````
# Structural
This type deals with Class and Object composition. This pattern focuses on decoupling interface and implementation of classes and its objects.

# Behavioural
This type deals with communication between classes and objects, that is how objects communicate with each other.


