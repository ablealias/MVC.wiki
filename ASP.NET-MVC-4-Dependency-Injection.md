In **Object Oriented Programming** paradigm, objects work together in a collaboration model where there are _contributors_ and _consumers_. Naturally, this communication model generates _**dependencies between objects and components**_, becoming difficult to manage when complexity increases.
![](https://github.com/ablealias/MVC/blob/master/dependency_model.png)

The _**Dependency Injection**_ pattern is a particular implementation of `Inversion of Control`. **Inversion of Control (IoC)** means that _objects do not create other objects on which they rely to do their work_. Instead, _they get the objects that they need from an outside source_ (for example, an xml configuration file).

**Dependency Injection (DI)** means that this is done without the object intervention, usually by a framework component that passes constructor parameters and set properties.

## The Dependency Injection (DI) Design Pattern
At a high level, the goal of Dependency Injection is that a client class (e.g. _the golfer_) needs something that satisfies an interface (e.g. _IClub_). It doesn't care what the concrete type is (e.g. _WoodClub, IronClub, WedgeClub or PutterClub_), it wants someone else to handle that, the dependency resolver (e.g. _a good caddy_). The **Dependency Resolver** in ASP.NET MVC can allow you to register your dependency logic somewhere else (e.g. _a container or a bag of clubs_).
![](https://github.com/ablealias/MVC/blob/master/dependency_injection_golf_model.png)

The advantages of using Dependency Injection pattern and Inversion of Control are the following:

* Reduces class coupling
* Increases code reusing
* Improves code maintainability
* Improves application testing
