# Long story short

Interface = an unchangeable set of methods that a class can inherit (or in Java speak, 'implement')

# Background

As you've already learned, objects define their interaction with the outside world through the methods that they expose. 

Methods form the object's interface with the outside world;

Examples of interfaces in real life (think **buttons**): 
- **TV Set Buttons** (interface between you and the electrical wiring on the other side of its plastic casing)
  - You press the "power" button to turn the television on and off.
- **Computer Mouse** (interface between you and your computer)
  - You press the "click" button to interact with your computer screen
- **iPod Buttons** (interface between you and the electrical wiring on the other side of its plastic casing)
  - You press the "play" and "pause" buttons to play and pause your music.
- **Google Search Engine Bar** (interface between you and Google Search Engine)
  - You type and submit information into the search engine bar to the Google Search Engine.
- **Printer GUI** (interface between you and the printer)
  - You press 'print' and 'scan' to print and scan pages with your printer.
- **TV Remote** (interface between you and the TV)
  - You press the volume buttons to control the level of sound of your TV.
- **Web Browser** e.g. Chrome (interface between you and web pages)
  - You use the URL bar and the back/forward/reload buttons to interact with web pages.

# Why use Interfaces in Java?

- An interface is a commitment/'contract' that the method signatures and variables in the interface constants (if you defined any) will not change.
- So consequently, you can create an interface and use it and you'll know that provided you stick to what's in that interface, the code isn't going to change and you're not gonna be breaking code anywhere.
- In Java, a class can only inherit from its super class. Therefore, interfaces are a good way of implementing inheritance to make up for Java's shortcomings.
- In Java, multiple inheritance is only possible by implementing several interfaces.

# How do we use Interfaces in IntelliJ and Java?

1. Have a class you want to create an interface for e.g. DeskPhone

![Desk Phone 1](https://i.imgur.com/TEXKazI.png)

2. Create an interface - **Java Class -> Interface -> Naming Convention for Interfaces (I + name of interface)** e.g. ITelephone

![Interface 1](https://i.imgur.com/pKcLPYq.png)

![Interface 2](https://i.imgur.com/WJbEn2Q.png)

![Interface 3](https://i.imgur.com/NVcbCkJ.png)

3. Implement the interface into your class e.g. public class DeskPhone implements ITelephone **N.B.** you must @Override the methods of an interface in your class

![I 1](https://i.imgur.com/QiJtja0.png)

4. Import methods from your interface into your class - **Right-Click -> Generate -> Implement Methods -> Ok**

![I 2](https://i.imgur.com/ray2iwE.png)

![I 3](https://i.imgur.com/OyFwQCp.png)

![I 4](https://i.imgur.com/iDNsLhH.png)

![I 5](https://i.imgur.com/qPjalCF.png)

5. Customise method bodies/add functionality to your class

![I 6](https://i.imgur.com/nFN4Fik.png)

6. Test your class's functionality in a separate Main file - **N.B.** Note that you can't instantiate your object from the interface. You set the interface for your object (ITelephone epactPhone) and then instantiate the object from the class (epactPhone = new DeskPhone(123456);

![I 7](https://i.imgur.com/dWDDr8v.png)

![I 8](https://i.imgur.com/UYxezT7.png)

It worked! :)

# Things to watch out for

- If you don't implement all the methods (with their appropriate parameters and return types) from the interface, your class will go red (unless it's abstract). If you know how interfaces work, that rigidity is probably something you want. 
- In **Test your class's functionality in a separate Main file**, note that you can't instantiate your object from the interface. You set the interface for your object (ITelephone epactPhone) and then instantiate the object from the class that uses your interface (epactPhone = new DeskPhone(123456);


Bibliography:
- [Oracle - What Is an Interface?](https://docs.oracle.com/javase/tutorial/java/concepts/interface.html)
- [Xerox - 35 Interface Innovations that Rocked Our World](https://www.xerox.com/en-us/insights/user-interface-examples)
- [Tim Buchalka - Java Programming Masterclass for Software Developers](https://www.udemy.com/java-the-complete-java-developer-course/learn/lecture/3705710#overview)


