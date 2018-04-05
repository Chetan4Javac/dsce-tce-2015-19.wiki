
There are mainly three reasons to use interface. They are-

It is used to achieve abstraction.

By interface, we can support the functionality of multiple inheritance.

It can be used to achieve loose coupling.

Interface looks like a class but it is not a class.Interface is declared by using interface keyword. It provides total abstraction, which means all the methods in interface are declared with empty body and are public and all fields are public, static and final by default. A class that implement interface must implement all the methods declared in the interface.

                      interface MyInterface
                  {
                      /* All the methods are public abstract by default
                       * As you see they have no body
                       */
                        public void method1();
                        public void method2();
                  }
                       class Demo implements MyInterface
                  {
                     /* This class must have to implement both the abstract methods
                      * else you will get compilation error
                      */
                     public void method1()
                  {
	             System.out.println("implementation of method1");
                  }
                     public void method2()
                  {
	             System.out.println("implementation of method2");
                  }
                     public static void main(String arg[])
                  {
	             MyInterface obj = new Demo();
	             obj.method1();
                  }
                  }

Output:
                    implementation of method1


NOTE: class implements interface but an interface extends another interface.
