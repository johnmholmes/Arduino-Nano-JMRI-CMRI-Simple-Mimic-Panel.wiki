With the new year just starting I wanted to revisit my original plans for the layout. At times last year I found myself getting side tracked with other layout control buses, which took my attention away from progressing the electronic side of the layout.

While I had been looking into various systems I feel for this layout the path I had already decided on was the best way to move forward with this year. CMRI is the easiest protocol to work with Arduino’s or ESP32 or Pi Pico’s in my humble opinion.

The reason for the investigations was due to the fact I was changing to a more local module approach for the layout, so it seemed to make sense to take a look at other systems. The last few weeks I needed to consider my position and thought hard on the best out come for me.

I will still investigate and document the can bus side as this is something I want to use for a none railway related project. The Cbus project has been put on hold for the next few months. As I want to spend the nest 2 months on getting more of the layout fully operational. As well as scenic work progressed.

The first thing I wish to tackle is this simple mimic panel for the dock area of the layout. This use to be connected to JMRI via a usb lead, and functioned well. I have now decided to remove the usb lead and use a RS485 module to connect to the layout control bus.

The docks has 3 possible positions for locomotives to go from. The first on is called dock platform one which is highlighted in blue. The second on is called dock platform 2 highlight in red. And finally we have the dock siding.

There are four turnouts that we need to be able to control from this panel. T1 is situated at the peel station area and controls either platform 1 or 2, T2 is used to allow the train to enter the peel approach area. T3 and T4 are linked as a cross over and allow access to the dock platform 1 and 2, and also allows access from platform 2 to the dock sidings.

We have 3 red led that represent block detection, these can be seen highlighted in red lettering. This may be a bit over kill as I could simply turn around and check to see if the station platforms are occupied, however I thought it would be fun to implement this in the panel. You could add logic to the system to stop you choosing the route if you wished.

So if you wanted to move a locomotives from dock platform 2 to peel platform 2 you can see we are in the red platform so we need to press the red button adjacent to  peel platform 2. this sends a message to JMRI to activate the rout and set all the turnouts to the required positions. This will be shown with the orange led showing the turnout positions.

Here you can see the Arduino Nano and the RS485 module all that is missing is the 12 volt power supply to power it from the Arduino shield power jack.

In this spreadsheet you can see the information regarding the Arduino Nano node, for use in, JMRI. You need to take note we are using the baud rate of 115200 for the communication speed.

In the first row you will notice we have given the node a number of 25, for the dock mimic panel.

We then have five columns, with the heading for holding the, variable names, location, node number, event number, and Arduino pin

you must also take note when it comes to the inputs, the event numbers look the same, however they seen differently by jmri. hence d1 p1 has the same number 25001, but uses pin A 0, on the Arduino.

Here in the Arduino I d e. we can see line 29, we include the, cmri dot h, library. this does all the hard work for us.

Line 31 we define the variable name, cmri address as 25.

Lines 33 to 50, we define the variables to use for the various led and push buttons.

in line 52 we give the cmri library, 3 bits of information, its node address in this case 25, 24 equals the number of inputs and 48 is the number of outputs the module could have.
Line 54 we start the void setup function.

lines 56 to 64 we setup the led pins as outputs.

lines 66 to 70 we setup the input pins to use the weak pullup resistors.

line 72 we setup the serial begin and set the baud rate, to 115200.

line 75 we start the void setup function
this will loop around continually while the unit has power to it.
line 77 we start the cmri process running.

line 79 this sets the state of the t 1 c led, to the value received from jmri  in bit zero which is 25001 in this case. The lines 80 to 87 do the same for there led states.

Line 90 is setting the bit zero, to be sent to  jmri for the current push button state on pin A 0, the pin is held at 5 volt when not pressed, so we use the exclamation symbol, digital read condition if it not pressed it is ignored.

lines 91 to 94 does the same for the rest of the pins.

Here you can see me testing out the panel, I will show the jmrI part in the next video very soon.