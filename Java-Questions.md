# **1. Why is Java called the “Platform Independent Programming Language”?**
  ## - Because Java have the interpreter to change the code to be the code for each OS. So, it can run and complies the program in every OS.


# **2. What is the difference between JDK and JRE?**
  ## - JRE is Java Runtime Environment. It made for run Java programs on the computer.
##   - JDK is Java Development Kit. Is made for everyone who want to do Java programming. In JDK have JRE ,the compilers and tools for Java programming.


# **3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?**
  ## - The primitive data types supported by Java are byte, short, int, long, float, double, char, String, and boolean.
##   - Autoboxing is automatic convert the primitive data types to their corresponding object wrapper clases.
##   - Unboxing is opposite of Autoboxing. It is convert the wrapper classes object to the primitive data types.


# **4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?**
  ## - Static is belong to the class. It make method, variable, block, and nested class access to every class without through an the object.


# **5. Why can’t you access “non-static variables” in the “static” context?**
   ## - Because non-static variables belongs to an object. So when you run the program, that program don't know what is the  variable or where is the variable that you want to use.


# **6. What is a constructor? What does a “default constructor” look like?**
  ## - Constructor is subroutine. It use for make an object and define values in that object.
##   - The default constructor look "public className(){}" when the name of class is className.


# **7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?**
  ## - The program create an new object every times when you use "new String();". So, the address of each objects are difference, but for each object maybe have the same values.
##   - When you create an new string by double quote, the program will find and use the same values as you created before create an new object.


# **8. What is the difference between the “==” operator and the “equals” method?**
  ## - The "==" is the operator of int.
##   - The "equals" is the method of String.


# **9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?**
  ## - the "String" can't change(modify) the value, but the "StringBuilder" and the "StringBuffer" can change the value.
##   - the "StringBuffer" is very slower than the "String" and the "StringBuilder".
##   - the "String" is store value in the Constant String Pool, but the "StringBuilder" and "StringBuffer" are store value in the heap.
##   - the "String" and the "StringBuffer" are thread safe, but the "StringBuilder" is not thread safe.


# **10. What is the difference between the “final” keyword and the “finally” keyword?**
   ## - The "final" keyword is the keyword to make the constant value and can't change
##    - The "finally" is a block to order a program do in this block.


# **11. What are Java’s “enum” classes?**
   ## - Java's "enum" classes are classes that allow variables to be a fixed set of constant.


# **12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?**
   ## - basic "Interfaces" of the Java Collections Framwork are "collection", "set", "list", "queue", "deque" ,and "map"