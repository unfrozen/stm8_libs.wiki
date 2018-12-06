If you would like to measure a distance up to ten or twelve feet with accuracy, an ultrasonic rangefinder may be a good solution. The HC-SR04 is an inexpensive example (I just bought ten on eBay for $1.20 each.) They have a narrow (15 degree) beam width, so you might want more than one in your device.

The library sends a 10 microsecond pulse to the ultrasonic device, and then the device sends back a pulse equal to the sonic round trip time. When the pulse is complete (generally 20 milliseconds or less), the library calls your callback function so you can do something with the distance value.

The STM8S103 has three fixed Timer2 inputs for the distance pulse. The trigger pins can be anything you wish. For the first time, I suggest that you start with the example program and modify it to your needs. This code is here:
https://github.com/unfrozen/stm8_tests/blob/master/test_ping.c

Use ```ping_init()``` with your configuration to initialize Timer2 and internal structures. Then use ```ping_send()``` with the channel number to start a ping. When the echo has returned, the library will call your callback function.

This library uses Timer2 capture, which gives very good precision. But I plan to create a different library that will not require Timer2, but use pin interrupts instead. The accuracy should be "good" and there would be no 3 device limit on the rangefinders. That's for the future.