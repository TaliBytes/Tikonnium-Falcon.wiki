## Goals

Did I meet my goals for this project? The bot is controlled via a webapp instead of a native app. This allows anyone to quickly and easily access the project. I feel far more confident working with a micro-controller and electronics. The principles are fascinating, enjoyable, and present interesting challenges to work through. I didn't end up implementing a camera. I didn't realize, until it arrived, that the camera I ordered was not as simple as wiring it to the Pico like I did with the I2C. It required it's own IC. Additionally, Picos are notorious for their poor performance in handling any kind of image processing.

I did reuse the original motors and make a controller to run the bot with. I actually took it to a family event and drove it around the feet of my relatives on cement. It was quite the experience... though, everyone did ask why it wasn't a vacuum anymore!

One goal I didn't originally list was regarding soldering. I've done very basic soldering (ie joining two wires together) for years now. This was my first time soldering at a smaller scale and I developed my soldering skills quite a lot during this project. That was an unexpected benefit!

## What Would I Do Differently?

I began this project using MicroPython instead of C/C++. I did this both for my familiarity with Python and because I knew this project wasn't going to have too much resource demand. I was surprised, however, to find the code running slower than I would have liked and I believe I just about pushed the Pico to its limit by hosting the access point and async web-server on it. This made controlling it a little difficult, as commands wouldn't reflect in the hardware until .5-.75s after the command was sent. This made the bot feel sluggish and difficult to use. The problem was initially a lot worse, actually. At one point I couldn't send more than 3-4 successive commands or the project would freeze entirely. I began use of the gc (garbage collection) library to better control resources.

C may have helped resolve this issue; it's faster with less overhead than Python and it's possible to code more aggressive resource management. On the flip side, it would have been slower to develop primarily because I have limited exposure to C (though I have worked with it just a little and do find it quite enjoyable). 

I used a Raspberry Pi Pico 2 W for this project. Like aforementioned, I pushed this little chip to its limit. I very likely wouldn't have been able to use the camera at all, given the resource management issues. Additionally, the only way to use the camera I purchased for the Pico would have been very difficult and certainly not a good solution. A better solution would have been something like an ESP32 with an integrated camera or camera-jack. Given that ESP32's are generally more powerful and would have allowed a camera, it may have been the better computer to use for this project.

This entire project is soldered and jumper-wire'd together. Eventually I would love to learn how to make PCB's so I could solder each component to one board and mount that board to the chassis. It would really finalize the prototype and give it a more professional aesthetic. Creating PCB's is something I intend to learn sooner rather than later, but it was also financially unavailable to me during this project.

## Final Thoughts

Truthfully, I'm quite proud of this project. I had some exposure to hardware programming during college, but I mostly oriented my degree toward software. Despite this, I was able to find the necessary resources to build this project and bring it to life. I learned a lot, enjoyed the process, and I'm excited for more! 