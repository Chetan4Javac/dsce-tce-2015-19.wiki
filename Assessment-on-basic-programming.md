1 How is Java Platform Independent?

2 JRE is a part of JDK but not vice versa. (T/F)

3 Write code to declare and initialize an array of int.

4 In which package is Scanner class defined?

5 Consider the code snippet  (T/F)

		if(true && false && true || false){

			System.out.println("True.");

		}

		else {
			
			System.out.println("False");

		}

6 What is the output?
 
   		public class temp 
		{
			public static void main(String args[])
			{
				int x=1;        
				if((boolean)x==true){
					System.out.println("True.");
				}
				else{
					System.out.println("False.");
				}
			}
		}
7 Find the output

 		public class temp
		{
			public static void main(String args[])
			{
				boolean ok=true;
				switch(ok)
				{
					case true:
						System.out.println("true");
					break;
					case false:
						System.out.println("false");
					break;
					default:
						System.out.println("default");
					break;
				}       
			}
		}
a. True             b. False      c.Error        d. Default


8 What is the output?

   		double x = 6.2;
		if(x-- >= 6.0)
			System.out.print("first ");
			 
		if(--x >= 5.0)
			System.out.print("second ");
		 
		if(x-- >= 4.0)
			System.out.print("third ");
		else
			System.out.print("fourth ");

a. first second third   b. first second fourth   c. first third   d. first fourth

9 Which operator is frequently used as a shortcut for the if-else statement?

10 What are the sizes of these primitive data types?
boolean ,char, int,double

11 Determine the output-

 		 public class Day {
		    public static void main(String[] args) {
		        int day = 2;
		        String dayType;

		        switch (day) {
		        case 1:
		        case 2:
		        case 5:
		            dayType  ="Monday";
		        case 6:
		            dayType = "Tuesday";
		            break;
		        case 7:
		            dayType = "Friday";
		        default:
		            dayType = "Invalid daytype";
		        }
		        System.out.println("It is a " + dayType);
		    }
		}
