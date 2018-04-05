
  Abstraction is a process of hiding the implementation details and showing only functionality to the user.It focuses on what the object does instead of how it does it.Hence An abstract class is used for achieving partial abstraction.

An abstract class can not be instantiated(creation of object of abstract class is not allowed).

 Abstract classes can be employed in situations where implementation to all the methods cannot be provided in a class.

  Any class that contains one or more abstract methods is declared as abstract. If the class is not  declared as abstract, which contains abstract methods we get compile time error. 

 An abstract class can include data member, abstract method, method body, constructor and main() method.

                       //Declaration using abstract keyword
                        abstract class A
                    {
                       //This is abstract method
                        abstract void myMethod();

                       //This is concrete method with body
                        void anotherMethod()
                    {
                       //Does something
                    }
                    }

 As we seen in the above example, there are cases when it is difficult or often unnecessary to implement all the methods in parent class. In these cases, we can declare the parent class as abstract, which makes it a special class which is not complete on its own.

NOTE: A class derived from the abstract class must implement all those methods that are declared as abstract in the parent class.
