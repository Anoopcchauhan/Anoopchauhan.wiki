1.1 An Introduction to Smart School Management system 

Let’s consider a school in which the functioning is automated. Every classroom has: 

Attendance:  As the student enters the class he will swipe the card on the RFID Reader. The card will be provided by the school. The card called as Tag will contain the name of student and respective enrolment number. The tag will also be provided for the teacher. This will register the log in and log off time of the students and teachers. The registration will be shown on LCD Display.

The alarm will be ranged automatically as the lecture gets over at intervals.
Using the IR sensor there is automatic switching on and off of the lights near the school at the night time.

If a student’s bunks the school, he won’t swipe his/her card and hence his/her log out time won’t be registered that will automatically send a SMS to respective parent through GSM.

2.1.1 BLOCK DIAGRAM DESCRIPTION
Radio-frequency identification (RFID) uses electromagnetic fields to automatically identify and
track tags attached to objects. The tags contain electronically stored information. Passive tags
collect energy from a nearby RFID reader's interrogating radio waves. Active tags have a local
power source (such as a battery) and may operate hundreds of meters from the RFID reader.
Unlike a barcode, the tag need not be within the line of sight of the reader, so it may be
embedded in the tracked object. RFID is one method for Automatic Identification and Data
Capture (AIDC).
In UART communication, two UARTs communicate directly with each other. The transmitting
UART converts parallel data from a controlling device like a CPU into serial form, transmits it in
serial to the receiving UART, which then converts the serial data back into parallel data for the
receiving device. Only two wires are needed to transmit data between two UARTs. Data flows
from the Tx pin of the transmitting UART to the Rx pin of the receiving UART.
The Intel 8051 is an 8-bit microcontroller which means that most available operations are
limited to 8 bits. There are 3 basic "sizes" of the 8051: Short, Standard, and Extended. The Short
and Standard chips are often available in DIP (dual in-line package) form, but the Extended 8051
models often have a different form factor, and are not "drop-in compatible". All these things are called 8051 because they can all be programmed using 8051 assembly language, and they all
share certain features (although the different models all have their own special features).
Some of the features that have made the 8051 popular are: ✔ 4 KB on chip program memory. ❖ 128 bytes on chip data memory(RAM)
❖ 32 bytes devoted to register banks ❖ 16 bytes of bit-addressable memory ❖ 80 bytes of general-purpose memory ✔ 4 reg banks.
✔ 128 user defined software flags.
✔ 8-bit data bus
✔ 16-bit address bus
✔ 16 bit timers (usually 2, but may have more, or less).
✔ 3 internal and 2 external interrupts.
✔ Bit as well as byte addressable RAM area of 16 bytes.
 
3.1 POWER SUPPLY 3.1.1 POWER SUPPLY BLOCK DIAGRAM 2-PIN BRIDGE FILTER 2-PIN SCREW REULATOR SCREW RECTIFIER CAPACITOR TERMINAL TERMINAL CONNECTOR: 2-PIN Screw terminal is basically a connector used to interface power supply section with other circuits through wires i.e. wires are inserted in connectors.
BRIDGE RECTIFIER: W10 full wave bridge rectifier is used to convert incoming AC signals
into varying DC signals i.e. it consists of ripple at the output. As a result, varying DC
signal is not suitable for electronic circuits unless they include a smoothing capacitor.
FILTER CAPACITOR: Filter Capacitor of 2200uf at output bridge rectifier is used to
provide less ripple at the output which is suitable for most electronic circuits. But their
output is not regulated hence we are using regulator at the output side.
REGULATOR: Regulator IC is used to provide constant DC or Smooth output with no
ripple. Regulator IC mainly used are 7805, 7809, 7812. 78XX represents positive voltage regulator and last two digits represent output voltage.
7805= +5V
7809= +9V
7812= +12V
There are many types of power supply. Most are designed to convert high voltage AC mains
electricity to a suitable low voltage supply for electronic circuits and other devices. A power
supply can be broken down into a series of blocks, each of which performs a particular function.

The transformer used in this circuit has secondary rating of 7.W. The main function of the transformer is to step down the AC voltage available from the main. The main connections are given to its primary winding through a switch connected to a phase line.
The transformer provides a 7.5V AC output at its secondary terminals and the maximum current
that can be drawn from the transformer is I Amp which is well above the required level for the
circuit.
The bridge rectified the AC voltage available from the secondary of the transformer, i.e. the
bridge rectifier converts the AC power available into DC power but this DC voltage available is
not constant. It is a unidirectional voltage with varying amplitude.
To regulate the voltage from the bridge rectifier, capacitors are connected. Capacitors Cl filter
the output voltage of the rectifier but their output is not regulated and hence 7805 is connected
which is specially designed for this purpose.
Although voltage regulators can be designed using op -amps, it is quicker and easier to use IC
voltage regulator. Furthermore, IC voltage regulators are available with features such as
programmable output current/ voltage boosting, internal short circuit current limiting, thermal
shut down and floating operation for high voltage applications.
The 78)0C series consists of three terminals via, input, output & ground. This is a group of fixed
positive voltage regulator to give and output voltage ranging from 5V to 24V.
These IC's are designed as fixed voltage regulators and with adequate heat sinking, can delivery
output current in excess of 1 Amp although these devices do not require external components
and such components can be used to obtain adjustable voltage and current limiting. In addition,
the difference between the input and output voltages (V in VO) called the dropout voltage must
be typically 2V even from a power supply filter. Capacitors C2, C3, C4, and C5 are small filters
which are used for extra filtering. LEDI& LED2 are used for Power ON indicator for ICI and IC2,
current-limiting resistors R2&R4, which prevents the LED's from getting heated and thus
damaged.
Description: 125 KHz RFID reader with serial and Wiegand26 output format. Features: 1. Easy
interface to computer serial terminal through DB9 connector or direct interface to
microcontroller via onboard connectors. 2. Onboard buzzer and led for indicating card
detection. 3. Onboard switch (SEL) for selecting Serial Wiegand26 output format or RS232
output
4. TTL RS232 signals are available on Male header & 10 pin FRC Box header. Technical
Specifications: 1. Supply Voltage - 9V to 12V DC 2. Operating current - 50mA 3. Operating
Frequency - 125 KHz 4. Read Distance – 5 to 10cm. Output Data format: 1. Wiegand26
(format)
Bit 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 Note P D D D D D D D D D
D D D D D D D D D D D D D D D P P E E E E E E E E E E E E O O O O O O O O O O O O P
Note: E: Summed for even parity O: Summed for odd parity P: Parity (even or odd) D: Data code for card: the data will use the last 24 data bits of card 2. RS232 interface format:
10 ASCII DATA (card no.) + 2 ASCII DATA (XOR result)
1. Data baud rate - 9600 bps 2. Data bit - 8bits
3. Parity Check- None 4. Stop bit - 1 Testing of RFID card reader. Connect RFID card reader to
the serial port and to the supply. In Hyper terminal use settings as Baud rate “9600”, Parity
“None”, RTS & CTS check on none for that. Then bring tag to sensor. You will get Tag ID. reading
in Hyper terminal window. 3.2.2 RFID TAG
Description: This is a basic RFID Tag Card/Keyfob used for presence sensing, Aceess Control etc.
Works in the 125kHz RF range. These tags come with a unique 32-bit ID and are not
re-programmable. Card/Keyfob is blank, smooth, and mildly flexible.
Features:
1. EM4001 ISO based RFID IC.
2. 125kHz carrier
3. 2kbps ASK
4. Manchester encoding
5. 32-bit unique ID 6. 64-bit data stream [Header +ID + Data + parity]
3.3 Microcontroller
Definition: -
An embedded microcontroller is a chip which has a computer processor with all support
functions (clock & reset). Memory (both program and data) and I/O (including bus interface)
built into the device. These built in functions minimize the need for external circuits and devices
to be designed in the final application.
3.3.1 The 89C51 microcontroller
The AT89C51 is a low -power, high-performance CMOS 8 -bit microcomputer with 4K bytes of
Flash programmable and erasable read only memory (PEROM). The device is manufactured
using Phillips's high -density nonvolatile memory technology and is compatible with the industry - standard MCS-5 I instruction set and pin out. The on -chip Flash allows the program memory to
be reprogrammed in -system or by a conventional nonvolatile memory programmer. By combining a versatile 8 -bit CPU with Flash on a monolithic chip, the Phillips AT89C51 is a
powerful microcomputer which provides a highly-flexible and cost-effective solution to many
embedded control applications.
The AT89C51 is designed with static logic for operation down to zero frequency and supports
two Software selectable power saving modes. The Idle Mode stops the CPU while allowing the
RAM, timer/counters, serial port and interrupt system to continue functioning. The Power
-down Mode saves the RAM contents but freezes the oscillator disabling all other chip functions
until the next Hardware reset.

id4[] = {"4500416AA3CD"}; //Achutha4 //uchar code card_id5[] = {"5200B0A48FC1"}; //uchar code card_id6[] = 