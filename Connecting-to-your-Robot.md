In order for the program to connect to Network Tables, you need to be connected to your robot, and the program needs to know what the IP address of the robot is. There are several ways of doing this.

## Automatic IP Retrieval from Driver Station

This is the easiest and recommended way of obtaining the IP address from the robot, as it requires very little manual work. First, connect to your robot, then open the Driver Station. Once the driver station is opened, the program will automatically retrieve the IP address from the TCP Port in the DS.

## Determining the IP Address from your Team Number

_NOTE: This will not work when running a robot simulation_

If the program fails to receive the IP address from the Driver Station, it will then try to determine it from either your team number or manual input. To have it use your team number, click the settings gear at the top of the screen, and enter your team number in the `Team Number` text field. Turn on the toggle for `Use Team # for IP`, and then click `Close`. The program will attempt to connect to the IP address that correlates with your team number.

## Manually Entering the IP Address

If you are running a simulation and don't have the Driver Station opened, then this is how you will connect to the robot, otherwise, use the 2 methods above.

First, click the settings icon at the top of the screen. Make sure the `Use Team # for IP` is unchecked, once it is, you can manually enter the robot's IP address in the `IP Address` text box. Once you hit enter and `Close`, the program will attempt to connect to the IP you entered in the text box.

# Connection Status

At the bottom of the screen, there is text displaying your connection status to Network Tables. If you are not connected, there will be red text displaying `Network Tables: Disconnected`. If you are connected, then there will be green text displaying `Network Tables: Connected (<IP Address of Connection>)`.

_When you are disconnected from your robot, all widgets will be disabled._