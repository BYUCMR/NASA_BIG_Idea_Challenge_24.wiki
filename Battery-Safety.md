# Introduction
The batteries used in this project are 3S 1300mAh 45C 11.1V LiPo batteries. An explanation of each of these designations can be found [here](https://www.rogershobbycenter.com/lipoguide/). LiPo batteries have the potential to combust if not handled, charged, and discharged properly. Any student who will be working with the batteries is required to read this wiki and receive a hands-on training before handling the batteries.

<img src="media/LiPo_battery.jpg" alt="LiPo Battery" width = 300.0>

## Battery Procedure
All LiPo batteries require a special charger that reduces the risk of a battery fire during charging. The chargers used for this project are capable of balance charging/discharging, meaning that they can connect to each cell individually. This is important because it ensures that each cell is charged to the same voltage, resulting in safer operation.

There are three designations for the charge on our batteries: Charged (~12.6V), Storage (~11.4V), and Discharged (<11.3V). Each designation has its own storage container with the battery & cell voltages marked on the side.

**NOTE:** A battery voltage of 11.1V - the 'nominal' voltage for these batteries - means the battery is **low** and needs to be charged.

<figure>
    <img src="media/Charger.jpg" alt="LiPo Battery Charger" width = 600.0>
</figure>

### Steps for Charging
0. Before charging a battery, use the battery tester to determine the overall battery voltage and the voltage of each cell. Only charge a battery if it needs it, but only use batteries that are mostly or fully charged. During the charging period, someone must be present in the room at all times. Even if you sit at the desk with the charger, leave a personal item such as a phone, wallet, or keys next to the charger to ensure you don't forget about the battery and leave.

    <img src="media/Battery_Tester.jpg" alt="LiPo Battery Tester" width = 600.0>

1. Plug the charger into a wall outlet, flip the switch on the back of the module, and confirm that the charger powers on. The screen should display the message shown below.
Press the '+' and '-' buttons to select the battery type if 'Lithium' is not already displayed. Press the 'Enter/Start' button to confirm the selection.

    <img src="media/Program_Select.jpg" alt="Charger Screen" width = 400.0/>

2. Connect the battery to the charger using the XT60 and JST connectors. The XT60 connector is used to connect the battery to the charger, while the JST connector is used to connect the balance leads. The battery should be connected as shown in the image below.

    <img src="media/Battery_Connections.jpg" alt="LiPo Connected to Charger" width = 400.0/>

3. Place the battery in the protective charging case and fasten the velcro tab. This is a safety precaution in the event that the battery experiences thermal runaway during charging.

    <img src="media/Safety_Case.jpg" alt="Battery in Charging Case" width = 400.0>

4. Use the '+' and '-' buttons to navigate to the 'LiPo Balance CHG' option. The charger will automatically detect the battery type (11.1V (3S)) once any button is pressed. If a voltage other than 11.1V (3S) is displayed, **DO NOT** proceed to charge the battery. See the troubleshooting section for alternate instructions. The charging current (displayed on the bottom left) is recommended as 1.3 A (1C). Charging current should never be set to higher than 2.6 A (2C), per manufacturer's specifications.

    <img src="media/LiPo_Balance_11.1V.jpg" alt="Charger Screen" width = 400.0>

5. If the correct voltage is displayed, press and hold the 'Enter/Start' button. The charger will run a battery check and display the expected configuration. If the configuration is correct, press the 'Enter/Start' button again to begin charging.

    <img src="media/Battery_Check.jpg" alt="Battery Check" width = 400.0> <img src="media/Confirm_Battery.jpg" alt="Battery confirmation" width = 400.0>

6. The charger will display the charging status, including the charging voltage (different from the current battery voltage), current amperage, and the amount of charge that has been added to the battery (see below). The charger will automatically stop charging when the battery reaches the desired voltage and beep to indicate it's finished.

    <img src="media/Charging_Status.jpg" alt="Battery Status" width = 400.0>

7. Once the battery is fully charged, disconnect the battery from the charger and store it in one of the "Fully Charged" battery holders. Turn off the charger, unplug it from the outlet, and put it away.

    <img src="media/Fully_Charged.jpg" alt="Fully Charged Battery" width = 400.0> <img src="media/Charge_Me.jpg" alt="Drained batteries" width = 400.0>