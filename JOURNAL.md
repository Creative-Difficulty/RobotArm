# Robot Arm with 5 degrees of freedom — Journal

NOTE: All dates are in dd.mm.yyyy format.

## Entry 1: 8 hours 05.07.2026

Researched and talked to Claude about robot arm specifications, asked some very beginner robotics questions along the way. Then I researched sample projects and their components as well as the components they use and the design of their supporting structure. I found some very impressive robot arms, however I noticed that most were not capable of the payload which I want to move.

Initially I wanted to use generative design and let Autodesk Fusion figure out the optimal arrangement of material to support the payload on the tip/head of the arm, but realized that generative design is out of my wheelhouse with my experience, so I pivoted to CNC'd aluminium.

Currently I am deliberating whether to use precut alminium tubes for the primary load bearing part of the arm to lower the cost. I haven't found a supplier  with specs that are relevant to robotics or parts that are meant for robotics, so for the time being, I'm sticking to CNC'd aluminium while I start designing the Arm in Fusion.

I also researched stepper motors and found the NEMA series, which I will likely use. One thing I am still confused about is how to mount the motors so that they are fixed and their shaft turns the arm. Another thing I need to figure out is how to securely attach the motor shaft to the part of the arm it's supposed to turn without slipping. Maybe gears are the move here? I will also likely use a belt drive for some of the joints, to balance the center of mass and not have any heavy motors too far from the base of the arm.

## Entry 2: 5 hours 10.07.2026

I continued researching different robot arms and comparing NEMA motors, I also found out that it's just a size standard and says little about the mechanical specifications of the motor itself (force, etc.).

I decided to reduce the DOF to 4 by removing the wrist roll (J5) joint to reduce complexity, due to me never having built a robot arm arm before.

I started seriously looking for motors for the base yaw and found this after consulting claude (I tried to look for other sources on this but found very few that stated the exact model of motor they used): <https://www.omc-stepperonline.com/nema-17-stepper-motor-with-high-precision-gearbox-gear-ratio-10-1-magnetic-encoder-1000ppr-4000cpr-17hs15-1684d-eg10-ar4>, which seems ideal due to the integrated planetary gearbox (low torque, high speed -> low speed, high torque).

I am currently trying to fit the NEMA 17 motor (pretty big in x,y,z dimensions) onto the baseplate (pretty small, 20*20*1cm). The only way I can imagine the motor fits is by placing it with the sahft straight up, which considering its length of 9,95cm without the shaft, is a slight obstacle to a good design.

## Entry 3: 2 hours 11.07.2026

![](./journal_imgs/1.png)
Started modeling the baseplate of the robot arm  (10mm thick aluminium btw) and modeled little supports on each corner to hold the J1 stepper motor in place. I still need to figure out whether I need to added tolarances to the supports so the motor can slide in cleanly, or if its aight like this. This took longer than expected, because I messed it up multiple times and had to reset/redo it.

I also added a BOM with some more detailed fields to make it easier to track expenses for both me and the reviewers later.

TODO: Figure out if J1 support tolerances are needed

## Entry 4: 1 hour 12.07.2026

Found a suitable bearing for the base yaw and imported it into Fusion. Its the "iglidur® slewing ring PRT-03", from a german company and for 80€ it's looking like very good value compared to much of the low quality bearings being sold at that price. It's a little overkill for my needs, but a 10x safety margin never hurt nobody.

Bearing with a ring to mount it in and a small cutout in that ring to route the NEMA 17 J1 motor cables out:
![](./journal_imgs/2.png)


## Entry 5: 5 hours 12.07.2026
Added a plate to screw in the screws to fix the outer ring of the bearing to the moving robot arm. The non-moving ring, the inner one, can be screwed straight into the base, with holes already in place.

![](./journal_imgs/3.png)

TODO: Fix holes getting bigger at the bottom, even though they should be the same width.

Modeled a "holding" mechanism to attach the J1 stepper motor to the outer shell of the arm. I made the connecting pillars 1cm thick to make sure they can handle the torque of the motor: ![](./journal_imgs/4.png)

TODO: Either join all components making up the base together or find another way to attach them together.

Added a cover to half of the base cylinder with 4 M4x7 screws (modular architecture for easy assembly and repairs or upgrades) to put the J2 shoulder pitch motor onto: ![](./journal_imgs/5.png)

Additionally I decided to drop the camera-carrying requirement, because frankly I do not understand the complex Bearings and hub types needed to carry that amount of weight on a robtoic arm, which is why I am proceeding with a simpler design.

Added the J2 shoulder pitch motor with some small supports and modeled the counterpart to the shaft and the actual 3D Aluminium tube arm structure, which will either be bought separately and welded on or manufactured as is in the 3D model. Also added an almost 90° cutout form the hollow cylinder to allow for proper range of motion of J2 and the attached arm: ![](./journal_imgs/6.png)

Added the J3 Joint Stepper (Same model as J2) and made a little enclosure to hold it in place: ![](./journal_imgs/7.png)

Added another arm extension to reach J4: ![](./journal_imgs/8.png)
Placed J4 and added a mock sharpened tool attachment, added "safety" catchers to prevent arm from sliding off of motor.

RUNNING TOTAL: 21 hours
