**Welcome to Etopia** - European Training network Of PhD researchers on Innovative EMI analysis and power Applications.
----------------------------------------------------------------------------------------------------------------------
Ojective:
Inrush currents as well as other transient switching events may cause electromagnetic interference on devices in the local environment as well as interference with the power supply even causing black out conditions. This is especially concerning in weak or isolated microgrids. Considering the often intermittent nature of the faults and difficulty in diagnosing complex systems, the multi-channel time domain measurement setup has been created. The system allows measurement of voltage and current waveforms in multiple locations on a microgrid to provide a snapshot of system waveforms (voltage or current). The measurement system may act independently or connect with other units via network interface with synchronized data fed back to a personal computer or laptop. The units are designed to be mobile and is battery powered to allow versatility in measurement for many scenarios. In Figure 1 an image of two units are shown with the internal system components labelled including a RaspberryPi4 controller unit. Power banks to supply power to all system components, A network switch for communication and an integrated PicoScope USB oscilloscope with 7 BNC input channels available per unit.

The code in this repository contains software and setup instructions to enable other to assemble this device as well as operate it

Overview:
System components
![](https://github.com/ETOPIA-UTwente/MCSM/blob/main/components.png)
The components in the above image illustrate two labelled measurement units from two different profiles. I need not be assembled in this fashion but it does make it quite handy and mobile. The battery banks last for a long time and no unnecessary cables are lying around. Measurements of complex systems are already difficult to organise. No need to add to the confusion.

The major components include a Raspberry Pi 4 ( Some high sample rate measurements can push the performance of the RP4s so best use the latest version with the most RAM) and a Picoscope USB oscilloscope. Technically any Picoscope version with a PicoSDK available for it can be used. This software was written for the 4000 8 channel series. Modifying it for the 2000 or 5000 series is no big deal.
