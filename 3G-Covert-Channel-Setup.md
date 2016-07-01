My personal favorite 3G USB Sticks are:

1) Huawei E303
2) Huawei E173

I found E303 to be the best option for earlier Rasbian releases nd E173 to be working fine out of the box for Rasbian Jessie.

For the 3G connectivity control side i use www.weaved.com although other options for reverse connections exists when you own/control an internet accessible server.

![alt tag](http://i68.tinypic.com/29ar9qh.png)

On the WarBerryPi run the following commands to install the weaved service:

``` sudo apt-get install weavedconnectd ```

``` sudo weavedinstaller ```
