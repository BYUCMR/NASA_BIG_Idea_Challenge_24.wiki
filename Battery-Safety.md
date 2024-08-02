# Introduction
The batteries used in this project are 3S 1300mAh 45C 11.1V LiPo batteries. An explanation of each of these designations can be found [here](https://www.rogershobbycenter.com/lipoguide/). LiPo batteries have the potential to combust if not handled, charged, and discharged properly. Any student who will be working with the batteries is required to complete the [department LiPo Training](https://byu.myabsorb.com/#/online-courses/d97c9b8f-8740-4d79-a40d-394160894c27?=undefined), read this wiki, and receive a hands-on training before handling the batteries.

<img src="media/LiPo_battery.jpg" alt="LiPo Battery" width = 300.0>

# Battery Procedure
All LiPo batteries require a special charger that reduces the risk of a battery fire during charging. The chargers used for this project are capable of balance charging/discharging, meaning that they can connect to each cell individually. This is important because it ensures that each cell is charged to the same voltage, resulting in safer operation.

There are three designations for the charge on our batteries: Charged (~12.6V), Storage (~11.4V), and Discharged (11.3-10.5V). Each designation has its own storage container with the battery & cell voltages marked on the side.

**NOTE:** A battery voltage of 11.1V - the 'nominal' voltage for these batteries - means the battery is **low** and needs to be charged.

**WARNING:** Never use or charge a battery that is puffed, punctured, or damaged in any way. If you find a damaged battery, contact [BYU Risk Management](https://risk.byu.edu/) (801-422-4468) for assistance.

<figure>
    <img src="media/Charger.jpg" alt="LiPo Battery Charger" width = 600.0>
</figure>

## Steps for Charging
0. Before charging a battery, use the [battery tester](#how-do-i-use-the-battery-tester) to determine the overall battery voltage and the voltage of each cell. Only charge a battery if it needs it, but only use batteries that are mostly or fully charged. During the charging period, someone must be present in the room at all times. Even if you sit at the desk with the charger, leave a personal item such as a phone, wallet, or keys next to the charger to ensure you don't forget about the battery and leave.

    <img src="media/Battery_Tester.jpg" alt="LiPo Battery Tester" width = 600.0>

1. Plug the charger into a wall outlet, flip the switch on the back of the module, and confirm that the charger powers on. The screen should display the message shown below.
Press the '+' and '-' buttons to select the battery type if 'Lithium' is not already displayed. Press the 'Enter/Start' button to confirm the selection.

    <img src="media/Program_Select.jpg" alt="Charger Screen" width = 400.0/>

2. Connect the battery to the charger using the XT60 and JST connectors. The XT60 connector is used to connect the battery to the charger, while the JST connector is used to connect the balance leads. The battery should be connected as shown in the image below.

    <img src="media/Battery_Connections.jpg" alt="LiPo Connected to Charger" width = 400.0/>

3. Place the battery in the protective charging case and fasten the velcro tab. This is a safety precaution in the event that the battery experiences thermal runaway during charging.

    <img src="media/Safety_Case.jpg" alt="Battery in Charging Case" width = 400.0>

4. Use the '+' and '-' buttons to navigate to the 'LiPo Balance CHG' option. The charger will automatically detect the battery type (11.1V (3S)) once any button is pressed. If a voltage other than 11.1V (3S) is displayed, **DO NOT** proceed to charge the battery. See the [troubleshooting](#troubleshooting--faq) section for alternate instructions. The charging current (displayed on the bottom left) is recommended as 1.3 A (1C). Never exceed this value.

    <img src="media/LiPo_Balance_11.1V.jpg" alt="Charger Screen" width = 400.0>

5. If the correct voltage is displayed, press and hold the 'Enter/Start' button. The charger will run a battery check and display the expected configuration. If the configuration is correct, press the 'Enter/Start' button again to begin charging.

    <img src="media/Battery_Check.jpg" alt="Battery Check" width = 300.0> <img src="media/Confirm_Battery.jpg" alt="Battery confirmation" width = 300.0>

6. The charger will display the charging status, including the charging voltage (different from the current battery voltage), current amperage, and the amount of charge that has been added to the battery (see below). The charger will automatically stop charging when the battery reaches the desired voltage (30-50 minutes) and beep to indicate it's finished.

    <img src="media/Charging_Status.jpg" alt="Battery Status" width = 400.0>

7. Once the battery is fully charged, disconnect the battery from the charger. Turn off the charger, unplug it from the outlet, and put it away. The battery should be used immediately (within 24 hours). After a battery is done being used for the day, it should be discharged to storage voltage (11.4V) and placed in the storage container. See the next set of instructions for charging/discharging a battery to storage voltage.

    <img src="media/Fully_Charged.jpg" alt="Fully Charged Battery" width = 250.0> <img src="media/Charge_Me.jpg" alt="Drained batteries" width = 250.0>


## Steps for Storing Batteries
The ME department classifies a battery as 'in storage' if it will go unused for longer than 24 hours. Some LiPo batteries can be left at full charge for multiple days without adverse affects. When preparing a battery for storage, it should be discharged to 11.4V and placed in the storage container. Begin with steps 1-3 from the [charging instructions](#steps-for-charging) above.

1. Use the '+' and '-' buttons to navigate to the 'LiPo Storage' option. The charger will detect the battery type as before, and the same warnings apply.

2. Press and hold the 'Enter/Start' button, let the charger check the battery, and press the 'Enter/Start' button again to begin (assuming the displayed battery type is correct).

3. Once the charger has finished bringing the battery to storage voltage, disconnect the battery from the charger, turn off the charger, and put the battery and charger away.

# Troubleshooting & FAQ

## How do I use the Battery Tester?
The battery tester is a standalone reverse-voltage protected unit that enables you to quickly check the voltage of a battery and each of its cells. To use the tester, connect the JST plug to the leftmost pins on the tester (as displayed in the [image](#steps-for-charging) from step 0). If it doesn't turn on, just try pins until it works (you won't break it). The unit will beep twice (loudly) and display the total voltage, then automatically cycle through each cell voltage. If every cell is within a safe voltage, and within 0.5V of the other cells, the tester will remain silent and you can proceed to use or charge the battery. If any cell is below 3.5V, the tester will beep continuously. If a cell is below 3.2V or varies more than 0.5V from the other cells, the battery is no longer useable. In this case, **DO NOT** use or charge the battery. See the instructions in the [batttery disposal](#battery-disposal) section to safely get rid of the battery.

If you are unsure whether a battery is safe to use or charge, ask another student or professor for help.

## Charger displays the wrong battery voltage
This case should be rare, because a bad battery should be identified with the battery tester before connecting the charger. If the charger displays a 7.4V (2S) battery instead of a 11.1V (3S) battery, **DO NOT** proceed to charge the battery. Instead, disconnect the battery from the charger, use the [battery tester](#how-do-i-use-the-battery-tester) to confirm the battery and cell voltages are below the safe threshold, then follow the instructions in the [battery disposal](#battery-disposal) section.

## Battery Disposal
**NOTE:** The following steps are only for batteries that have dropped below their safe voltage range. If a battery is punctured or damaged in any way, contact [BYU Risk Management](https://risk.byu.edu/) (801-422-4468) directly.

For batteries that have dropped below their safe voltage range, BYU Risk Management has disposal bins placed around campus. Prior to dropping off a LiPo in one of the Risk Management bins, start by using a LiPo Killer to completely drain the LiPo to 0V. Tape off the XT60 and JST connectors with electrical tape to prevent the possibility of a short circuit and place the battery in one of the LiPo charging bags. Walk it over to the battery disposal tote just inside the loading door of the Clyde building (near the Rocketry lab) and place the battery (not the bag) inside. It's recommended to send a message in Teams updating the members of the lab. Return the charging bag to the charging station.

<img src="media/Drained_Battery.jpg" alt="Drained & Taped Battery" width = 400.0>

Updated 8/2/2024 by Spencer Stowell