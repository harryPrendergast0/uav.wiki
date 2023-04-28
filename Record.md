## The Drone:

## Frame Selection
This project aims to build a drone capable of carrying a high payload. To achieve this, a high level of thrust needs to be produced. Spinning larger props at a slower speed is the preferred method to achieve this. An 850mm frame, specifically the ZD850mm frame, is used.

## Motor Selection
Using simulation data, the DJI 4114 400kv motors with a 1555 prop were selected. These motors can provide approximately 2.5kg of thrust each, which is sufficient for carrying a high payload. Instead of buying them from DJI for almost $200, 6 motors were sourced from China for $25 each.
### Motor Specs:
KV -------------------------------------------------------400

Configu-ration ----------------------------------------24N22P

Shaft Diameter --------------------------------------5mm

Motor Dimension(Dia.*Len) ---------------------Φ46х35

Weight(g) ---------------------------------------------150g

ldle current(10)@10v(A) --------------------------0.5A

No.of Cells(Lipo) -----------------------------------4-8S

Max Continuous current(A)180S --------------30A

Max Continuous Power(W)180S -------------950W

Max. efficiency current (6-15A) --------------->85%

internal resistance --------------------------------62mΩ

## Battery Construction
A custom battery was built using Molicel P26A Li-Ion cells. These cells have a very high discharge current of 35amps per parallel, significantly higher than what is typically seen in 18650 cells. The battery consists of 6s 8p for a total of 56 cells. The battery also has a built-in BMS to manage power to and from the drone, making the self-charging process easier.

***


## Ecal Simulation:
![Gauges](https://github.com/harryPrendergast0/uav/blob/main/Ecal%20Gauge.png)
### Load Gauge:
10.4 is well within the load rating of the molicel battery.
### Hover Flight Time;
43.2 Minutes meets the requirements and some
### Eletric Power:
801 Watts is on the higher end, however this is at the maximum power and will not be maintained for long periods of time due to the required hover power only needing to be 98W

***
![](https://github.com/harryPrendergast0/uav/blob/main/Ecal%20Stats.png)
![](https://github.com/harryPrendergast0/uav/blob/main/Ecal%20Range.png)
![](https://github.com/harryPrendergast0/uav/blob/main/Ecal%20Current.png)


***
### 2/04/2023:
The drone is now in a a flyable state, all tuning has been completed both manual and autotune. It was exoeriecing some issues in auto tune do the to drones large size, however some manual tuning solved this. 

RTL functions have been tested and work reliably. This also means the fully autonomous functions should also be working
![](https://github.com/harryPrendergast0/uav/blob/main/photos/Drone%20flying.jpg)

***

### 28/04/2023:
A 5.8ghz VTX has been temporally attached to send live video data to fpv goggles this appears to be working well, this allows the operator to have a live view of the drone as it fly's its autonomous course. As well as this a gopro camera has been attached to record on board video. Below is a screen capture from this:
![](https://github.com/harryPrendergast0/uav/blob/main/photos/Areial%20view%20house.jpg)

I am considering installing a Digital video transmission system to live broadcast higher definition footage rather than the standard analog. 
A new Raspberry Pi model 4b 4gb has been purchased along with a 13mp 16mm camera to be used for open cv as well as image capture. 

A larger higher capacity battery is currently being built consisting of 48cells, 6 in series and 8 in parallel the total expected capacity is 20,000mah with 17,000mah being usable. This is estimated to give a consirderably higher flight time than the current battery as well as a much higher thrust to weight ratio. The expected hover flight of aproximatly 45 minutes

Ive also started testing with the open cv softwre and its use of the drone to indetify a landing pad and send commands to manovar the drone to land on the pad, so far this prooves to be a feasible aproach with the new higher difinetion Raspberry pi camera hopfully giving it a greater range of identification. The 