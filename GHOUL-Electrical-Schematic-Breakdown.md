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

As you might imagine this is crucial for GHOUL since it provides the payload with both location and time.

<img width="437" alt="image" src="https://github.com/user-attachments/assets/43060b4c-da81-41c5-9631-9c3b663cca2a" />

The GPS used here essentially does all the work for us since it's from Ublox and contains an antenna already. It's called the SAM-M8Q and it looks like this:

![](https://mm.digikey.com/Volume0/opasdata/d220001/medias/images/2117/MFG_SAM-top.jpg)


It primarily runs off of 3.3V power provided by the Teensy but will use BT2 as a battery backup to retain some data should it temporarily lose 3.3V main power. The data retained while running off of BT2 allows the GPS to keep time and lock onto satellites more quickly once 3.3V power returns.

D1 and R10 allow for 3.3V power to charge BT2 during normal operation. The diode (D1) ensures that current can only flow from 3.3V power towards the resistor R10 while R10 ensure that BT2 does not draw too much current while charging. Both of these components are very important for backup battery schemes like the one shown here.

The only other pins used on this GPS are the RXD and TXD pins. These provide a UART data connection to the Teensy and allow bi-directional communication. The 2 220 ohm resistors are _series termination resistors_ and are required for signal integrity reasons. **Note that GPS RX connects to the Teensy's TX and GPS TX connects to the Teensy's RX.**

In terms of component layout this is one of the few components where it matters quite a bit. The data sheet/integration manual specifies specific keep out areas among other things to ensure that the GPS can actually receive the satellite data.

# Nichrome Hot Wire

This circuit is crucial for enabling GHOUL to terminate flights. Without it we'd essentially never recover GHOUL.

<img width="705" alt="image" src="https://github.com/user-attachments/assets/cb9f5622-b7a5-4a2b-a394-918336dbebcb" />

In essence, what is happening here is that an LM1084 regulator is taking in power from the battery and outputting a relatively consistent 4 amp current out of pin 2 and eventually into pieces of nichrome. When current is applied, nichrome heats very efficiently and predictably and this is ultimately used to sever a piece of string and separate GHOUL from the balloon.

Whenever the battery is plugged in U1 (the regulator) can be considered "on." But, current isn't really flowing unless one of the MOSFETS is turned on. Much like with the heater mentioned earlier, these FETS act like switches and allow power to the pieces of nichrome to be turned on and off.

The connections between the regulator pins and the resistor R11 is not intuitive and is better explained in person. The point of it all though is that the heat generated by a pieces of nichrome wire is directly related to the current flowing through it. So producing a predictable current will result in predictable heating behavior.

# Power

This is my favorite part of pretty much any schematic even though it's usually pretty much the same every time. Take ENEE475 if you like this stuff.

![image](https://github.com/user-attachments/assets/3fc92180-a031-42b6-87e0-a671ba657309)

The TLDR; of this section is that it takes power from the battery and converts it into a nice clean 5V power source.

In the middle we have U4, a TPS62133 buck converter. It's a switched mode power supply that can convert a range of voltages down to a lower range of voltages. In this instance, it down converts whatever it is given to 5V, if it's given something close to 5V or less than 5V then it pretty much just outputs that.

I could go through a regurgitate exactly why ever component is here, but it's a useful exercise to read the datasheet in this instance, specifically the "Application and Implementation" section. Some things might not make very much sense in there at this point but I'm happy to talk it through.

[TPS62133 Datasheet](https://www.ti.com/lit/ds/symlink/tps62133.pdf?ts=1739379612049&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FTPS62133%253Futm_source%253Dgoogle%2526utm_medium%253Dcpc%2526utm_campaign%253Dapp-null-null-GPN_EN-cpc-pf-google-wwe%2526utm_content%253DTPS62133%2526ds_k%253DTPS62133%2526DCM%253Dyes%2526gclsrc%253Daw.ds%2526gad_source%253D1%2526gbraid%253D0AAAAAC068F1leMorxtr3RhFaprALwN3qr%2526gclid%253DEAIaIQobChMIr8mM_M2-iwMV8GpHAR2EzxGkEAAYASAAEgL9mvD_BwE)

There is also the TI Webench tool which essentially does most of the design work for you.

The reason that we do power conversion like this is because if we just plugged our battery into the Teensy it would break! While there are other ways of converting a voltage to a lower voltage (a variable resistor), this method results in over 90% efficiency most of the time. Since this is a battery operated payload that's also weight constrained (the battery is the heaviest thing for electronics usually), the higher our power efficiency the smaller battery we can use overall.

There are some points to be made about the layout of this schematic section which is well explained here: https://www.ti.com/lit/an/slyt614/slyt614.pdf?ts=1739352937843&ref_url=https%253A%252F%252Fwww.google.com%252F

# Miscellaneous

## P/T Sensor

Not too much to say here, this is a pressure/temperature sensor that provides great precision over the expected range of values during a flight (it's actually rated down to the pressure at 100k ft!). It communicates with the Teensy over I2C (pronounced "I two see" or "I squared see") which is a common data bus. Note here that two 10k pull-up resistors are on the I2C data and clock lines. **For a given I2C bus used there should only be one set of pull-up resistors.**

![image](https://github.com/user-attachments/assets/8b474405-eaf0-4a6a-bc78-7ed94a0725e3)

## Temperature Probe

This probe is attached to either the servo or the battery (usually the batter I think) to enable temperature control in conjunction with the heater. It communicates using a one wire protocol that is very common for these types of probes.

![image](https://github.com/user-attachments/assets/6e291279-c46f-4fe4-a5fa-c81898de3a05)

## Xbee

The Xbee is the radio used to communicate with Command and allows Command to rely information to GHOUL (things like vent and cut commands). The data in and data out lines are essentially just UART and plenty of libraries exist already to allow communication.

![image](https://github.com/user-attachments/assets/6abf3c91-949a-472f-81ba-43747e3cad05)