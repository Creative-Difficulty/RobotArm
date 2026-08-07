# RobotArm

![](journal_imgs/9.png)

## Highlights
- 4 Degrees of freedom (base yaw, shoulder pitch, elbow pitch, wrist pitch)
- Payload of up to ~500g with a reach of 0.5m from the base in every direction
- Rather cheap to manufacture
- Extremely sturdy base with capable bearing (can be reused for heavier-duty purposes)
- Modular Architecture of the Base: Lots of things can be removed/opened by unscrewing

## Electronics

I am using prebuilt modules to avoid having to design and manufacture my own PCBs. I have found that some 3D printer PCBs serve almost exactly the function I need - driving motors - and have decided to use one of those for this project. Specifically the BigTreeTech Octopus V1.1 (STM32F446-driven). The robot arm will be controlled by software originally intended for 3D printers, however since it's using very similar components, I expect it to work well.

## BOM
Find the detailed BOM for all supplies except electronics in the BOM.csv file.
| Description                                                                                                 | Price        | Justification                                                                                |
|-------------------------------------------------------------------------------------------------------------|--------------|----------------------------------------------------------------------------------------------|
| Motor & bearing cost                                                                                        | 732,72USD    |                                                                                              |
| BIGTREETECH Octopus V1.1 Control Board for Voron 2.4 Octopus V1.1 with F446 chip / With 6 PCs TMC5160T V1.0 | 132,84USD    | Control Mainboard + 6 stepper drivers                                                        |
| BIGTREETECH TMC2209 Stepper Motor Driver for 3D Printer 4PCS                                                | 26,43USD     | Driver PCB for second kind of stepper                                                        |
| CNC cost                                                                                                    | Manual quote | Design was too complex for JLCCNC to compute a quote automatically. Will work on fixing this. |
| Stepper motor PSU: Mean Well LRS-350-24 (24 V / 14.6 A)                                                     | 35,83        | https://www.amazon.com/LRS-350-24-Switching-Supply-350-4W-115Vac/dp/B013ETVO12               |
| Total (USD)                                                                                                 | 927,82USD    |                                                                                              |
