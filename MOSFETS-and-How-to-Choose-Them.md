The transistor is perhaps the most important invention of the 20th century. They are quite literally what allow us to build computers the way we do today. More specifically, the Field Effect Transistor (FET) is the really important kind.

I had to put that first bit in here because I'm a computer engineering major. As for why this is important to GHOUL you may have noticed that the PCB has 3 MOSFETS on it. We use these to turn on both nichrome heating elements as well as the heating pad used to regulate battery temperature.

MOSFETS have many parameters which are important. Thankfully, selecting the proper FETs for our use case is not too involved.

# How a MOSFET Works

I should be able to handle this, I took an entire device physics class (shout out ENEE304 and Neil Goldsman). If you're interested in the class I took here is the page: https://user.eng.umd.edu/~neil/enee304/, since Neil is such a cool guy the textbook is free.

The the most basic way to understand a transistor is that it is an electrically controlled switch. **You can open and close it by applying different voltages to its "gate" pin. Once you apply the right voltage to the gate pin you can conduct electricity between the Drain pin and the Source pin.** There are a few different ways of creating a transistor but the most widely used today are Field Effect Transistors (FETs).

Below is a picture of the schematic symbol for a N-Channel and a P-Channel MOSFET. You'll notice that the difference between the two is the direction that the arrow in the center is pointing.

![image](https://github.com/user-attachments/assets/0a34845f-7712-47d0-80c6-e1ff317b916d)

Basically, the idea is depending on the type of FET and the voltage present between the Gate and the Source (Vgs), the FET will either conduct or not conduct electricity.

For an N-Channel MOSFET, when Vgs is great enough, the FET "turns on". For a P-Channel MOSFET, when Vgs is small enough, the FET "turns on". Once the FET is on, it can conduct current from the Drain to the Source, or vice versa.

For those interested, this is because depending on the structure of the silicon in the device (whether it has a N-type channel or a P-type channel) different voltage values will create a conducting channel of charge carriers. It's not very complicated but it is also quite literally (baby) quantum mechanics.

Anyways, the point is that depending on the type of FET and Vgs, it will either conduct or not conduct.

TLDR; N-Channel on if Vgs = High voltage (5V, 10V, etc.), P-Channel on if Vgs = 0V.

## Removing some of the simplifications

Ok now that we get how to turn FETs on and off we can talk about what "on" and "off" actually mean. Very simply put, you might be tempted to think of FETs as binary devices, they are either on or they are off. While this is how we are going to use them, this is not how they actually work. 

In actuality, "on" actually just means that the resistance between the Drain and the Source pins is very low (like 1 mOhm if possible). Similarly, "off" just means that the resistance between the Drain and the Source pins is very high, so high you can't reasonable conduct across it.

Since we can apply an analog voltage to the Gate pin, we can actually have a resistance across the Drain and Source pins that is neither very high nor very low. You can think of this as a FET that is partially "on." In this case you can conduct some (even a lot) of current through the FET but it will also be dissipating a fair amount of power. You can also have FETs that only really turn on at a Vgs of something like 10V, so even if you apply a 3.3V or 5V signal to the gate pin, the FET won't turn on.

As an example, the IRF540N is a relatively common N-Channel MOSFET. Below is a graph from the datasheet that shows the current it a conduct vs the applied Vgs. (Current conducted here is directly related to the resistance across the Drain and Source terminals of the FET, higher current means lower resistance). The entire point of this graph (and you'll find them in any good FET datasheet) is that there is not one single Vgs value at which a FET will turn "on." In fact, "on" is actually a range of values. Furthermore, you will see a value quoted in these data sheets known as the "Gate to Source Threshold Voltage" (or some variation of that) which might lead to you to believe that the FET is fully on past that threshold. In fact what this actually means is that after this threshold the MOSFET is able to conduct some (small) amount of current, not necessarily the amount you actually need to conduct.

<img width="429" alt="image" src="https://github.com/user-attachments/assets/4662d471-bd2c-4547-a03d-30a5ee47b8f9" />

# Picking a MOSFET

Basically, this comes down to picking a FET that will be sufficiently "on" at the voltage you are able to apply to its gate. For instance, the IRF540N referenced above is really meant to be driven with a Vgs of 10V. This is obvious from the datasheet because basically every test case is given with a 10V Vgs. You can technically turn it on with only 4V at the gate but that's pointless.

