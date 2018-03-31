## Inheritance

In OOPS paradigm inheritance addresses **generalization** and **specialization** of classes along with **code re usability**:

Consider classes as below:

**Person** class with member attributes **firstName**, **lastName** and **address**

**Student** class with member attributes firstName, lastName and address, **usn**, **courseName**

**Employee** class with member attributes firstName, lastName and address, **employeeID**, **salary**

In the above scenario,
Person can be made a generic or super class to Student and Employee specialized or sub classes. Inheritance makes it possible.

By making Student and Employee as sub classes of Person class they inherit attributes firstName, lastName and address from super class. One has to just declare other specific attributes such as usn and courseName in case of Student and employeeId, salary in case of Employee class.

For source code on inheritance please checkout source code from repository using SVN client.