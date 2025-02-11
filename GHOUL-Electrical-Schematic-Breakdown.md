I don't think I've ever fully broken down a schematic in such depth that it's approachable. Since I have to graduate I figure now is a good time for that. 

-Shipman

# Teensy & More

This section features a Teensy 4.1 along with a few extras that didn't fit nicely somewhere else.

![image](https://github.com/user-attachments/assets/86a9b571-cb57-44ac-ab26-af0921196e0e)

## The Teensy
The big yellow rectangle in the center is the **schematic symbol** for the [Teensy 4.1](https://www.pjrc.com/store/teensy41.html). This is a microcontroller board that features a fairly overkill ARM Cortex-M7 microcontroller from NXP. From our perspective on this board, we just need to give it 5V power, connect it to ground, and connect its pins to whatever we want. Each little numbered line coming off the symbol is a pin on the board that we can connect to things on our board. Note that in this case we have left a lot of the pins unconnected because we don't need them.

You'll note that the symbol for the Teensy kind of resembles the real life thing. This is not always the case and is not necessary. As you'll see, **schematic symbols are merely abstract representations of the connections that we can make to a component.**

## The Servo
On the left you'll find _M2_ which represents the connector we'll use to connect to the flap servo. It gets 5V power and ground, along with a PWM signal from the Teensy to control the servo angle.

## The RTC Battery
This is just a coin cell battery that the Teensy charges and uses to retain date and time information when there is no 5V power available. On the board itself this symbol appears as a battery holder that we fit a coin cell into.

## The Voltage Divider
This is the first ever resistor network you'll probably learn. All it does is scale down the voltage at +BATT by a factor, in this case Vdiv = 0.4*(+BATT).

The Teensy can read the voltage on this pin and determine the voltage of the battery which is useful for a variety of things. The divider is necessary here because the max voltage the Teensy can accept on a pin is 3.3V, past this point it will start to break!

## The Heater & MOSFET
The heater here is used to warm either the battery or the servo depending on what we decide. The MOSFET here acts as an electrically controlled switch. For our purposes they can be thought of as conducting (closed) when a positive voltage above a certain threshold is applied, and off (not conducting) otherwise.

It needs to be between the load (heater) and ground here due to how the device works. In this case the control voltage at the gate (pin 1) needs to be above the voltage at the source (pin3). Going much further in-depth is not really relevant for now.

# GPS

# Nichrome Hot Wire

# Power

# Miscellaneous