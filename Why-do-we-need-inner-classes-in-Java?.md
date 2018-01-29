Link: https://www.quora.com/Why-do-we-need-inner-classes-in-Java

Inner classes are used for logical grouping of classes. In cases where your class B is used only by class A it’s better to put Class B as an inner class to Class A. This improves encapsulation and readability of the code. We have different ways to implement inner class a) static nested class b) inner class c) anonymous class. We have to understand baisc differences between them to use it efficiently.

a)

Static nested class: Static nested class do not have access to the non static members of its enclosed class. So static nested class is just like any other top level classes. You don’t need instance of parent class to access the static nested class. Static nested class can be effectively used for singleton object 
creation ( i don’t usually prefer singleton creation unless its required for use case which is rare scenario ) . But this is fairly simpler way for singleton object creation than enum and DCL.

Link: Correct implementation of initialization-on-demand holder idiom

Eg for static nested class: Entry class in Linked list class.

b)

Inner class: This allows you to share some members between the parent and inner class. You need an instance of parent class to create instance of inner class. In this case, you define inner class because it makes sense to define some functionality inside a separate class (inner class) but still parent class should be able to access it. This is more than just logical grouping.

E.g.: ListItr class inside linked list class

c)

Anonymous class: This is not actually an inner class. If you want to implement a functionality only once, then it makes no sense to define a separate class. So in this case, you can define anonymous class.