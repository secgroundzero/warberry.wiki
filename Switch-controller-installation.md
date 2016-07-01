If you want to manually choose when the scripts to start running you can implement a hardware toggle switch.

I drilled a small hole on the top of the casing to fit the switch as shown below.

![alt tag](https://github.com/secgroundzero/warberry/blob/master/SCREENS/WPi-switch.JPG)

Create a controller bash script to call the switch script

``` #!/bin/sh ```

``` cd /home/pi/WarBerry/warberry/ ```

``` sudo python switch.py ```

Save the script as start.sh


