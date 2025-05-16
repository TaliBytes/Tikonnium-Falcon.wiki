## Hardware

The first step in this project was to determine exactly what I was working with. I began by opening up the robot to take a look at its circuits. 

![IMG_6041](https://github.com/user-attachments/assets/63c71c4a-9b46-423b-b8f8-c2e2db2c51c8)

Pictured here is a "dust roller" motor, the right wheel motor (just under the dust roller motor), and a motor spinning a little "sweeper" on the bottom of the vacuum. Besides the dust roller motor, this is all reflected over onto on the left side of the bot. Additionally, a WIFI chip and controller board are seen on the left and top of the image. Jumper wires run between the controller board, motors, and IR sensors.

From here, I removed the controller board, WIFI chip, IR sensors and dust roller motor. None of these would be needed, given that this was intended to become a controllable robot, not an automated vacuum.


![IMG_6046](https://github.com/user-attachments/assets/c23eeac3-d8bf-4bfb-bff5-15470410319c)

At this point, I removed the wheel motors in an attempt to diagnose _why_ the bot was having issues with "getting stuck on air." Turns out, the motors are just old. They are no longer powerful enough to move on regular carpet but they are just enough to move on hard floor (which is what I intend to do for this project). As such, I'm simply reusing the motors instead of replacing them. I added my own leads, color coding them for consistency's sake, then reinstalled them.

In this above picture of the wheels, the base of the bot can also be seen (top left). On the left side of the bot is a speaker that is still installed but is not utilized currently. In the center is the blower motor which I also removed. On the right is part of the mop feature (inlet from the tank out to the sprayer) which has also been removed. 


![IMG_6065](https://github.com/user-attachments/assets/68608df8-4407-4a32-9a52-e809e410bc70)

Now that everything was stripped and I had more specific direction for the project, I installed basic electronics. Here, I have a Raspberry Pi Pico 2 W which is running Python code (in this image, powered by my computer USB). I have a motor controller which one of the motors is connected to; a test 9v battery is directly wired to the motor controller as well. I'm holding two signal wires to the motor controller to test the circuit. This allowed me to ensure my basic wiring was correct before more permanently wiring everything. It was also around this point in time I purchased a variety of different wires (ie, female to female, male to male, female to male) so prototyping would be quicker.


![IMG_6085](https://github.com/user-attachments/assets/7680e5b4-8cb2-48a5-bb05-f30f9e509dd9)

Being more confident in the basic circuitry I had run thus far, I chose to reuse the original battery from the bot. I cut the original male-lead wires so I could split them between the motor controller and the Pico. However, this battery is 16.8v, significantly higher than the allowed 5v maximum a Pico can handle. As such, a voltage step down IC is used just before the Pico. This version of the test circuit used a resistor and LED to simulate pulses to the motors, as to preserve battery life while I worked on the project (no recharging circuit was integrated _yet_).


![IMG_6112](https://github.com/user-attachments/assets/c48c3ef2-1149-4099-b952-e5bd075856dd)

At this point, I knew that it was necessary to integrate a new charging circuit because the old one was integrated into the original controller board. First, I added a switch to toggle between "on" and "off/charge" (the power switch cannot be seen behind the wires in this image, but it is placed facing outside the chassis directly next to the charger circuit). Second, I replace the power wire with an inline fuse to ensure protection of the electronics in case there was any shorts or over-draws on the battery. Third, I added in recharging circuit.


![IMG_6114](https://github.com/user-attachments/assets/d6cfd4cc-c2a9-464f-a251-b90f5f335e02)

At this point, the battery power wire was protecting the circuit using a fuse, a switch was used to switch the common wire (ground to battery) with grounds between the "on" circuit and "off/charge" circuit, and a USB-C charge circuit was in place and programmed to the appropriate 16.8v. Everything is mounted to the chassis of the bot using electronics tape or glue. As such, I replace the top of the chassis over the electronics. As seen above, I planned ahead to fit the electronics in within the small footprint of the original dust/dirt collection area of the bot. This allows for a few things such as the ability to manipulate the electronics further with ease, the ability to keep the programming USB cable attached (it just fit around structural elements of the bot), and the ability to show the electronics to interested friends and family.

## Software Issue Solved With I2C

I began working extensively on the programming now that all of the critical electronics were in place. I always begin my projects with a config file. I usually store globally scoped key value pairs such as access keys, names, etc... Essentially, a list of constants that can be manipulated before the code runs. This project ended up using the name for a hosted wireless access point (wifi), password, and TCP port (locked to 80) in the config file, though that is not where it began. 

The config file actually started with, yes, the name and password of an access point, but it was one that it would join instead. For example, hosting a hotspot on my phone that the Pico could connect to. This was a poor long term solution, but it enabled me to continue working on the rest of the code until a better solution was available to me. That better solution was in the form of an I2C display which arrived later in the project. 

![IMG_6557](https://github.com/user-attachments/assets/8027d42f-c0b0-4bcb-90f9-85e8d75cf41c)

I had a little trouble with the I2C display at first, simply because I was unfamiliar with programming these devices. I first had to determine the correct driver for my display (SSD1306) then find a library compatible with it. I found an older [Adafruit SSD1306](https://github.com/adafruit/micropython-adafruit-ssd1306) library commonly used for these devices running with an Arduino. It has a text function built-in, enabling me to create a quick and easy text interface. A [newer version](https://github.com/adafruit/Adafruit_CircuitPython_SSD1306) of the library is now available, but I just need something extremely simple and lightweight, thus I chose the older one. I installed the I2C display where the old cleaning brush was stored. Here is the final version of the circuit:

![circuit-diagram](https://github.com/user-attachments/assets/57db93f4-0386-419d-939d-c7ff18da07bb)
![IMG_6560](https://github.com/user-attachments/assets/162cdab9-4470-407c-baa7-2b32b3c52bdf)

Upon power-on, the I2C shows a splash screen reading "Tikonnium Flacon" ... running updated code to now host a hotspot instead of join one, the Pico establishes its access point and starts listening for requests. Once this start up is finished, the I2C displays the WIFI name, its password, and the IP of the Pico so anyone can connect to it.

## Microcontroller Software

I'd like to share my thought process with my code here. The top of the main.py file imports necessary libraries and initializes (and sometimes sets) global variables. Next, the if __name__ == '__main__' conditional runs at the end of the file. First, the splash screen turns on, the getConfig() is called. getConfig() is a function I wrote and use frequently to read the config.config file and assign values to global variables. Once the config is loaded in, network library is used to establish a wireless access point. The I2C display then is updated to show the host, password, and website (IP) for a client device to connect to and control the bot through. Finally, an asynchronous server is started via the startServer() function.

startServer() uses the established access point information to open a port (80 HTTP) on the IP (usually 192.168.4.1) and continuously listen for requests on it. Requests are handed off to the handleRequest() function.

handleRequest() breaks the request into headers (using parseHeaders() function) and the payload (rest of handleRequest() function). I had a little trouble at this point, because occasionally the packets overflowed my hard coded 1024 byte limit; I had put this in place assuming the requests from the client were going to be minuscule since they would only include basic commands. This turned out to be incorrect and I added defensive programming to keep listening for a short period of time or until the content-length header and body portion of the request actually matched. This ensured the Pico would bog down waiting for an incomplete request forever while also listening for multi-packet requests. Now having headers and a complete body, constructResponse() is called.

constructResponse() immediately calls the getContent() function, passing the request headers and payload to it. More detail about getContent() will be reviewed next, but the short version is it generates the payload for the server (Pico) response. Once the content is available, constructResponse() parses response headers to send a proper response. The response is returned to handleRequest() which then writes the response and transmits it to the client.

getContent() determines the request path or application from the client. A blank path or /home indicates the "controller" page (simple HTML, CSS, and JS, including an AJAX script to send commands, more later). /favicon.ico returns the project icon. /command bridges between the hardware and client inputs. When /command is called, it attempts to unpack the json data from the request to determine what the command was and (when applicable) the value associated with the command (eg stop command vs throttle command with throttle value). Once this information is available, the executeCMD() function is called, with the data passed to it.

executeCMD() uses the command and value to execute various functions. These various functions, such as tikoSetLeft() or tikoReverse() run hardware code to make the bot physically do something. Some of the buttons are placeholders on the controller, and instead of doing something they return a status message. The status message (blank by default) is passed back to getContent() and the message value is assigned to "content." This is ultimately returned to the client via the original AJAX request where the client adds it to the "statScreen" to display the message (unless it is blank). 

Various commands are pre-programmed into the bot. These include stop, reverse, forward, turn left (90deg), turn right (90deg), set left (motor), and set right (motor). These commands use PWMToDecimal() and decimalToPWM() functions to convert between different values so the client portion of the application translates seamlessly to the actual hardware. 

## Client/Controller Software

The home.html page is the controller page. It is very simple. First, the entire background is a placeholder for a live camera feed (more in my reflection). Second, a stats "screen" is place in the bottom middle to display response information from the server when applicable. On the left and right side of the stats screen are the left hand and right hand side of the controls. Up sets Tiko to move forward, down to move in reverse, left turns 90deg left, right turns 90deg right, B full stops, and both sides have a throttle control for manual movement. Both the stats screen and controls are semi-transparent to allow the full camera view through.

JS is involved by listening for click and change events on the controls. These events call the sendControl(e) function, which parses the control into an AJAX request and sends it to the server. The server response is handled in the showResponse() function. JS was also used to add keyboard support by mapping certain keypresses to the various control buttons and sliders. 

![IMG_6589](https://github.com/user-attachments/assets/ff93749e-0576-45fa-a1ae-18f4955172ea)
Here, I have the controller pulled up on my iPad, next to the finished bot.