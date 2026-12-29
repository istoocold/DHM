
# JOURNAL
#NOTE  I really don't remeber the Dates so This Project have ~18 Lapses.
I will dictate the lapse in details so reviewer will have idea what is happening in which Lapse.

## Project description
when I cycle with my buddy I face some problems, some related some not. 
likewise:
If I am leading and I need to turn left vehicles behind me is at risk to hit me and also have sign my friend now my friend now if I press for left Indicator, the left indicator light up and indication that I am turning left on my buddy's handle bar.
 - It have a GPS module( NEO-6M)
- ESP MCU button etc.


### [Lapse -1 ](https://lapse.hackclub.com/timelapse/lgu2oFc8ERbd) ~ 50 minutes
So I started with writing all the company names and basic protocols in the text file, started researching the ISM band for Arduino because it has very ultra-low power consumption, but I didn't use that. I also researched about speakers, like one of the speakers for horn and other alarm clocks. Then I researched about some inertial measurement sensors, like very ultra-low power wearable applications. They have accelerometers, gyroscope and six-axis sensors with I2C and SPI both.

Then I put on the list of some push-to-talk switches, though at the very later I used joystick at last. Then I got to know about the ESP-NOW protocol, which is basically a very good protocol to communicate between two ESPs without any third-party support. This is basically for the indicator light which will be in the back of the bicycle, and can be connected wirelessly from the handlebar.

Then I'm searching for some preferable ESP boards like ESP32-C3, XIAO ESP32-C3. The XIAO ESP32-C3 is like the most preferable one, but the C6 seems to be a better find, a more refined version. So I go with C6 and download its symbols from SnapEDA and import it in my KiCad, then start working on schematics.

Then I also added a U.FL antenna to communicate, then LED module for indication, like which direction the indicator is turning on right now. The LEDs are very confusing because I don't have enough pins for six LEDs. The amber LED seems very good because it can emit many different colour lights, ranging from green to dark red, though it didn't seem to fit because we still have a problem with the number of GPIO pins.![alt text](images/image-1.png)![alt text](images/image-2.png)
![alt text](images/image-3.png)

### [Lapse - 2](https://lapse.hackclub.com/timelapse/O3ojtpU0LP3b) ~ 1.5 hours
So I started with researching about different LEDs like I already thought. I got to know about RGB LEDs, like three pins in a single PCB board. But again, it requires too many GPIO pins, which I'm already hitting on very low capacity.

Then I got to know about daisy chaining, the WS2812B lights. So it's like three lights on a single GPIO pin, and we can connect and control it using a daisy protocol. It was like a very good, basically addressable LED, so each LED has three colours. I added it in my footprint.

Then I researched about joysticks, researched many like seven pins, etc., but the COM092, the PS2-style joystick was the most preferable because it has only five pins and was working great, taking only two GPIO pins for directional control and one for the push button. So max three and minimum two GPIO pins it can acquire.

And by the way, I was updating all this in my text file.![alt text](images/image-4.png)![alt text](images/image-5.png)
![alt text](images/image-6.png)![alt text](images/image-7.png)![alt text](images/image-8.png)


### [Lapse-3](https://lapse.hackclub.com/timelapse/irulEfEZ06gl) ~ 4 hours


So I started with looking at another example of earlier schematics I made for charging and power modules, but I didn't have that much. I started adding power connections for the brake light sensor, calculated the GPIO and signal pins, then I started looking for a very good pushbutton. Though it didn't help that much, as later I used the pushbutton on the joystick itself. I researched for about 10 minutes for the pushbutton.

Then I added MCP73831T-3.5 for voltage regulation. I also added the MAX98357A amplifier. Then I added the pins for a speaker and started wiring the joystick, basically attaching labels to each component here, not exactly wiring. You may notice some web tasks in between, just to search which pins to wire, the output voltage or read some documentation.

Then I wired the amplifier. There is a problem I hit because the speaker will only have a pad. It will connect to the amplifier directly on the board. The amplifier is a separate PCB with two pins to attach the speaker. So you may see some error in the Gerber file, but it's actually not an error. I also added AMS1117 for voltage regulation. Then I added a capacitor to the amplifier and started wiring the labels to the main MCU. I also added a pad for the horn, labelled it and connected it to the amplifier.

Then I labelled and added a resistor to the MCP voltage regulator and connected it to the battery system, battery raw and voltage output. I also added a slide button, though it may change later. It will be internal, not always external, and the battery charging is still a WIP. I don't want to add battery charging because it may experience some moisture while cycling, like if stuck in rain or something. That's why I exposed that.

In between I figured out that the pads I had were not sufficient in size. So I started making custom pads and increased the pad size from 3 mm to 5 mm. I made these pads for seven pins, five pins, four pins, three pins, whatever I needed. Then I started assigning footprints to every component, SMD footprints to the daisy LEDs and pads for most of the wiring because I will wire that. There was an inbuilt footprint for the PS2 joystick, so I imported it, same for MCP73831.

Then I imported all the things into the PCB editor, though I didn't start PCB editing right now and the footprints were still very unmatched. Also, I forgot to import the MCU footprints, so I have to import those later at the very last.

![alt text](images/image-9.png)![alt text](images/image-10.png)![alt text](images/image-11.png)![alt text](images/image-12.png)![alt text](images/image-13.png)![alt text](images/image-14.png)![alt text](images/image-15.png)![alt text](images/image-16.png)
### [Lapse - 4](https://lapse.hackclub.com/timelapse/JOtSAu0ztYuD) ~1.7 hours

Then I imported the footprint of the ESP32 and assigned it in the editor. I started working in the PCB editor by checking the pins and placing the components and connections correctly. There were a few tweaks, as the MCP was not connected correctly. I also assigned footprints to the two capacitors.

Then I made a few tweaks to the references, as they were not correct. I was confused about polarized and non-polarized capacitors, so I searched for suitable ones that I could buy in India, whether axial or radial. This involved some research, reading datasheets, and making changes to the schematics and footprints.![alt text](images/image-17.png)![alt text](images/image-18.png)![alt text](images/image-19.png)
![alt text](images/image-20.png)![alt text](images/image-21.png)![alt text](images/image-22.png)
![alt text](images/image-23.png)
### [Lapse - 5](https://lapse.hackclub.com/timelapse/4RQSnJ4d4WFJ) + [Lapse-6](https://lapse.hackclub.com/timelapse/xi9aJYNWSFoo) + [Lapse -7](https://lapse.hackclub.com/timelapse/x8Kh9EF8qBAt) 3.5 hours


I corrected the references of some parts and started routing the components. First, I placed the parts in the correct positions and orientations so that I wouldn't have to run too many wires for ground or long wires to other places. I don't think I can explain every connection in the journal, so I'll just explain the basics here. The lapse will be very helpful. I combined the fifth and sixth lapses because the fifth lapse was only 27 minutes.

Then I started correcting some labels and routing most of the parts. When I looked at the pinout of the XIAO ESP32-C3 again, I made a few tweaks to the input and output pins because some pins did not support the functions I needed.

As the power pads of the MCU are situated on its bottom surface, which will sit against the custom PCB, I cut a hole in the custom PCB that aligns with those power pads to gain access to them. Then I rerouted the wires around that cutout and started making the edges of the PCB. Most of the time was spent making the PCB edges properly curved and symmetrical.

In the last third of the lapse, I started sketching the basic shape of the handlebar in CAD. I imported the PCB using PCB CAD in FreeCAD and started making the sketch for the handlebar with dimensions according to the PCB. Then I extruded the sketch, made the solid box hollow, and put the PCB inside. This took around half an hour of the last lapse.![alt text](images/image-24.png)![alt text](images/image-25.png)![alt text](images/image-26.png)![alt text](images/image-27.png)![alt text](images/image-28.png)![alt text](images/image-29.png)![alt text](images/image-30.png)![alt text](images/image-31.png)![
    
](images/image-32.png)![alt text](images/image-33.png)![
    
](images/image-34.png)![alt text](images/image-35.png)![alt text](images/image-36.png)![alt text](images/image-37.png)![alt text](images/image-38.png)![alt text](images/image-39.png)

## I started PCB designing from here, and you may notice a little less detail in the journal. Explaining what is happening in 3D designing is pretty hard and exhausting, so it's better to refer to the lapses. I tried my best to explain as much as I could in the journal.

### [Lapse - 8](https://lapse.hackclub.com/timelapse/rLVeZR_PdKIE) ~  1hr
So, I started with 3D designing the case. First of all, I made a sketch for the gap for the three lights, took the measurements, checked the dimensions, and then pocketed it out.

Then I made a little change to the GPS. I added a sketch and a footprint for the same GPS, the NEO-6M. Then I made a few changes to the PCB. I made screw holes in the PCB to hold it onto the board, imported the newly edited PCB, placed it in the correct position, and started making a sketch for the screw holes on the enclosure, aligned with those on the PCB.![alt text](images/image-40.png)
![alt text](images/image-41.png)![alt text](images/image-42.png)![alt text](images/image-43.png)

![alt text](images/image-44.png)
### [Lapse - 9](https://lapse.hackclub.com/timelapse/_v-Jg5rU2f-F) ~ 2.5hr
Next, I imported a 3D model of the joystick for exact measurements and a cutout on the enclosure. I imported it from EasyCAD and placed it in the correct orientation. Then I made a ShapeBinder of the joystick to use as a reference for the cutout, and cut out the proper length and width to fit it into the enclosure. It took around an hour or so. The sketch was pretty complex, so the outline was very detailed. Then I added screw points for the joystick, and it was mostly done.

Then I resketched the clamping part in Krita to figure out how it would basically work.![alt text](images/image-45.png)![alt text](images/image-46.png)![alt text](images/image-47.png)![alt text](images/image-48.png)![alt text](images/image-49.png)


### [Lapse - 10](https://lapse.hackclub.com/timelapse/pPIRxRLktVQm) ~ 2.9 hours 
Then I imported a 3D model of the amplifier. The two pins of the amplifier are not on the PCB but are integrated as clamp-in pins on the amplifier breakout board itself. That's why it was needed to give anyone revisiting this project a general idea of how the wiring works.

Then I started to change the LED design a little because I thought it wasn't very visible to anyone who was actively cycling and looking at the LEDs. So I thought of making an elevated platform and putting the LED footprints there. It was very hard to carve out, so I had to make two or three attempts. But extending the LED footprints from the main PCB wasn't possible.

So I started making a new schematic for the daisy-chained LEDs, as I had done previously. I added two solder pads to power them and edited a solder pad with a proper label. I took the solder pad for the LED lights, and there will be another PCB for the LEDs. I imported the schematic into the PCB editor, assigned the footprints, routed everything, and started making the switch outline for the new PCB.![alt text](images/image-50.png)
![alt text](images/image-51.png)![alt text](images/image-52.png)![alt text](images/image-53.png)
### [Lapse-11](https://lapse.hackclub.com/timelapse/iw-xR--zG6Vq) + [Lapse-12](https://lapse.hackclub.com/timelapse/p18zBcKlUjrG) ~ 1.7 hours
Then I completed the outline of the separate LED PCB. I started reworking the inclined display for the LEDs and imported the new LED PCB into the enclosure in FreeCAD. I placed it and checked the framing, but I had forgotten to make screw holes for it. So I had to edit the PCB outline again to add screw holes.

Initially, I thought of adding a screw hole on one side, but that would make it loose and increase vibrations. So I added screw holes on both sides. The outline took around half an hour because I wanted a curved outline that matched the screw holes, which was completed in the 12th lapse.![alt text](images/image-54.png)![alt text](images/image-55.png)![alt text](images/image-56.png)
### [Lapse-13](https://lapse.hackclub.com/timelapse/GxMRZpE-fNUw) + [Lapse-14](https://lapse.hackclub.com/timelapse/0UC3MO9HWLfq) ~ 2.9 hours
Then I imported the new LED PCB into FreeCAD and adjusted it to fit the inclined display. As I already mentioned, it was very hard to make a pocket for the inclined display, both for the user and for installing it. So I recreated the whole inclined part, making it a little wider and increasing its length to fit the screws. Then I carved it out from the front for the display and from the bottom to connect the wires to the PCB itself.

Then I started reworking the inclined LED display again because it was not very good. I had made it a little too short lengthwise for the screws, so I had to recreate it. This time I used proper measurements and referred to some online tutorials, though I didn't record the time for that. This time it fit correctly. It took around 1.5 hours to recreate it. Then I fitted the PCB there and chamfered the edges of the whole enclosure.![alt text](images/image-57.png)![alt text](images/image-58.png)![alt text](images/image-59.png)![alt text](images/image-60.png)![alt text](images/image-61.png)

### [Lapse-15](https://lapse.hackclub.com/timelapse/526N0J44zGZe) + [Lapse-16](https://lapse.hackclub.com/timelapse/siM38uVwdNfe) ~ 2.5 hours
Then I started sketching out the back panel for the PCB. First, I removed all the PCBs inside to get a clear view of the back of the enclosure.

I used a reference outline from the other body, following the edges of the carved-out enclosure to make the back panel. But I needed it to be curved, so I used a curve function that wasn't working with the design I was working on. It was very frustrating. I could make the curve, but I couldn't make a proper back panel because its curve didn't match the front one. That was the problem.

I didn't want to make it too complicated, as a 3D printer may not print such small details accurately anyway. So I used a normal curve, like an arc, and redrew the curve by hand for the back panel.![alt text](images/image-62.png)![alt text](images/image-63.png)![alt text](images/image-64.png)![alt text](images/image-65.png)

### [Lapse-17](https://lapse.hackclub.com/timelapse/-8dsM2Ux9PZ-) ~ 2.2 hours
Then I had a problem. The curve I made by hand didn't really match the curve of the back panel and enclosure properly, so there could be leakage. I decided to go with three or four straight lines to make the back panel shape, using two very short straight lines for the edges.

Then I added a ShapeBinder of the main enclosure to get the back panel to fit accurately. I added screw pillars and carved holes in them to attach the back panel to the main enclosure. There were around three or four screw pillars for attaching the back panel, including one in each of the first two corners and one somewhere in the middle, not exactly symmetrical.

Then I extruded the back panel and checked it.![alt text](images/image-66.png)![alt text](images/image-67.png)![alt text](images/image-68.png)

### [Lapse-18](https://lapse.hackclub.com/timelapse/Zcg7VjS7cEQw) + [Lapse-19](https://lapse.hackclub.com/timelapse/Y7L4g82bVh3K) ~ 2.6 hours
Then I fixed the back panel and started sketching the clamping mechanism on it to clamp the controller onto handlebars of different sizes and widths on most bicycles. I decided to go with a semicircular clamping mechanism.

The sketch was very complex, to be honest, and it took a while. I made two symmetrical, sickle-like clamps so that as you tighten the screw, the clamps move inward. The two parts of the clamp are attached to the controller's body. This whole process took around two hours in this lapse.
Then I aligned the clamp to the body and started drawing screw holes in the main enclosure to attach the clamp to the body. I added a ShapeBinder in the main enclosure. Instead of fixed screw holes, I made pill- or capsule-shaped cutouts for the screws so that both clamps could move independently, even before clamping anything.

Since every plastic filament is not very stretchable, I used the screws to clamp the mechanism itself while allowing both parts to move independently. There were two capsule-shaped cutouts in a collinear orientation, allowing the clamps to move.


![alt text](images/image-69.png)![alt text](images/image-70.png)![alt text](images/image-71.png)![alt text](images/image-72.png)![alt text](images/image-73.png)

And this is the final one. **Sayonara!**

