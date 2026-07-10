# Robot Arm with 5 degrees of freedom — Journal

NOTE: All dates are in dd.mm.yyyy format.

## Entry 1: 8 hours 05.07.2026

Researched and talked to Claude about robot arm specifications, asked some very beginner robotics questions along the way. Then I researched sample projects and their components as well as the components they use and the design of their supporting structure. I found some very impressive robot arms, however I noticed that most were not capable of the payload which I want to move.

Initially I wanted to use generative design and let Autodesk Fusion figure out the optimal arrangement of material to support the payload on the tip/head of the arm, but realized that generative design is out of my wheelhouse with my experience, so I pivoted to CNC'd aluminium.

Currently I am deliberating whether to use precut alminium tubes for the primary load bearing part of the arm to lower the cost. I haven't found a supplier  with specs that are relevant to robotics or parts that are meant for robotics, so for the time being, I'm sticking to CNC'd aluminium while I start designing the Arm in Fusion.

I also researched stepper motors and found the NEMA series, which I will likely use. One thing I am still confused about is how to mount the motors so that they are fix and their shaft turns the arm. Another thing I need to figure out is how to securely attach the motor shaft to the part of the arm it's supposed to turn without slipping. Maybe gears are the move here? I will also likely use a belt drive for some of the joints, to balance the center of mass and not have any heavy motors too far from the base of the arm.

## Entry 1: 5 hours 10.07.2026

I continued researching different robot arms and comparing NEMA motors, I also found out that it's just a size standard and says little about the mechanical specifications of the motor itself (force, etc.).
