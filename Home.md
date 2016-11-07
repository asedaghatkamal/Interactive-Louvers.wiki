Welcome to the Interactive-Louvers wiki!

My proposal is to build an Louver system which interact and respond to human's body: The intent is to control the light for environmental purposes and also give privacy to the inhabitants.

Summary

The Horizontal louvers are to control light and block the sun light and give privacy when we need them but the should control to be more efficient by  human and the ones that are more high-tech still need constant attention of the human controlling them remotely. There are sensors as parts of this project which are sensitive to light and intensity of light. the brighter and warmer they turn to block the sunlight, vice versa. The other part of the project which is about privacy is another set of sensors which send the command to stepper motors connected to the louvers to block the view by getting close to it from outside and become open from inside. 

The main goal of the project is to control the lighting in summer and winter in a way that let the sunlight in on winter and block the sunlight on summer. This has a tremendous positive effect on environment because it control the temperature inside a building. It also gives more privacy based on which side of the louver need it and it interact which human body juxtapose to it.

Component Parts

Hardware: there's a frame with louvers, connected to 

A relay, to control power to the device. (OUTPUT)
A current sensor, to measure the power usage of whatever is plugged in to the device. (INPUT)
A wifi chip, to transmit power usage data to the cloud and receive on/off instructions from the cloud. (INPUT & OUTPUT)
On the software side, there's a web page that shows you the power consumption over time of whatever is plugged in to your outlet, and allows you to remotely turn on or off the power to whatever is plugged in. This software will have a few main components:

A database, to store reported current usage data. (DATA)
A user login system, to uniquely identify people coming to the site and connect to the correct devices. (DATA)
A graphing system, to draw out historical power usage data. (OUTPUT)
A few buttons to control the on/off state of the devices. (INPUT)
Block Diagram

Smart plug block diagram

Challenges

I anticipate working with 120V to be challenging and require special consideration as the failure modes are potentially lethal. I plan to research best practices with working on high-voltage projects and will apply those practices to my work.

Working with wifi may also prove challenging, and is a requirement for this project; making sure I can build this pieces is a top priority.

I also have limited experience working with graphing systems and cloud databases, but my experience suggests that this project is doable, if complicated. In order to reduce the risk, I plan to experiment with these two pieces a little more before committing to this component of the project. (If this doesn't work out, there will not be a "historical data" piece of the project, but everything else should work fine.)

Finally, building a web interface can also be quite complicated, so I expect that will take a lot of time to get right, but a rough version should suffice for the project.

Timeline

What parts of the project do you anticipate you will complete in each of the next 5 weeks?

Week 1: Write proposal.
Week 2: Acquire hardware components: relay, current sensor, wifi, and build a prototype circuit with those pieces.
Week 3: Build a first version of the software that displays current power usage and an on/off switch.
Week 4: Integrate all the components together and debug.
Week 5: Present complete project.