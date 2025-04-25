The transistor is perhaps the most important invention of the 20th century. They are quite literally what allow us to build computers the way we do today. More specifically, the Field Effect Transistor (FET) is the really important kind.

I had to put that first bit in here because I'm a computer engineering major. As for why this is important to GHOUL you may have noticed that the PCB has 3 MOSFETS on it. We use these to turn on both nichrome heating elements as well as the heating pad used to regulate battery temperature.

MOSFETS have many parameters which are important. Thankfully, selecting the proper FETs for our use case is not too involved.

# How a MOSFET Works

I should be able to handle this, I took an entire device physics class (shout out ENEE304 and Neil Goldsman). If you're interested in the class I took here is the page: https://user.eng.umd.edu/~neil/enee304/, since Neil is such a cool guy the textbook is free.

The the most basic way to understand a transistor is that it is an electrically controlled switch. You can open and close it by applying different voltages to its "gate" pin. There are a few different ways of creating a transistor but the most widely used today are Field Effect Transistors (FETs).

Below is a picture of the schematic symbol for a N-Channel and a P-Channel MOSFET. You'll notice that the difference between the two is the direction that the arrow in the center is pointing.

![image](https://github.com/user-attachments/assets/0a34845f-7712-47d0-80c6-e1ff317b916d)


