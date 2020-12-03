# Welcome to the ECE4180-Pingpong_Ball_Shooter wiki! 
Wiki page for the final project in Georgia Tech ECE4180: Embedded Systems Design, Fall 2020.

**Team Members:** Neel Narvekar, Connor Truono, Tony Wineman

## Parts List:
1. Robotic arm kit (1)
2. Servo Motors (2)
3. 12V Solenoid (1)
4. VL53L0X LiDAR (1)
5. Raspberry Pi 4 (1)
6. Pi camera (1)
7. Ping pong ball(s)
8. 5V Relay (1)
9. 12V Power supply (1)
10. Breadboard (1)
11. Jumper wires

## Project Description:
The goal of this project is to create a ping pong ball cannon that can automatically aim itself to hit any cup. Perfect for any college party!

We accomplished this by putting our _Embedded Systems Design_ skills to good use, using a Raspberry Pi to control an array of peripheral hardware to accomplish this goal in a user-friendly fashion! In addition, we explored the use of CAD models and 3D printing and to create a proper barrel.

All of our code was written in Python and can be found in this GitHub repo: https://github.com/NeelNarvekar/ECE4180-Pingpong_Ball_Shooter
The external library __VL53L0X Python interface on Raspberry Pi__ by __cassou__ was used to interact with the LIDAR TOF sensor.

## Setup

1. Install required libraries
- Tkinter: `sudo apt-get install python-tk`
- Picamera: `sudo apt-get install python-picamera python3-picamera`
- RPi.GPIO: `pip install RPi.GPIO`
- Pigpio (should be preinstalled)

2. Enable required interfaces
- run `sudo raspi-config`
- Under the interfaces section, enable I2C and the Camera

3. Run the program
- run `python3 gui.py`



## Schematic:
![129342160_435260504147839_5452285941601668298_n](https://user-images.githubusercontent.com/33188523/101075585-395df400-3570-11eb-94b6-33d03a1925bc.jpg)

This schematic shows the wiring connections between the pi and all peripherals. It also details the exact pins that were used on the Raspberry Pi.

## Source Code:

See here: [Source Code](https://github.com/NeelNarvekar/ECE4180-Pingpong_Ball_Shooter/blob/main/gui.py)
![129631702_835318287261823_9081453109402454082_n](https://user-images.githubusercontent.com/33188523/101092289-6f5aa280-3587-11eb-9b47-a5a3f0d795c7.png)

## Photos:
![129014430_439958903665409_4076589644453647088_n](https://user-images.githubusercontent.com/33188523/101075590-3b27b780-3570-11eb-9817-5c5d190d64f3.jpg)

Hardware setup of our ping pong ball shooter. All of the hardware is mounted to a wooden board for stability, and the Pi's power comes from a USB-C power connector.

<img width="552" alt="Screen Shot 2020-12-03 at 11 24 29 AM" src="https://user-images.githubusercontent.com/33188523/101077788-4fb97f00-3573-11eb-845b-aa438487e598.png">

3D printed barrel to stabilize the ping pong ball for consistent launches.

## Videos:


## Future Improvements:

There are many ways that this project could be improved for future iterations:

### Solenoid Cannon
While our solenoid was the largest the lab could offer, it did not provide the power to achieve the desired ping pong ball range. The issue was not that it could not push the ping pong ball properly, of course. Those things are light! However, the speed at impact was the limiting factor on how fast the ping pong ball could be struck. A solenoid with higher force rating and a lighter core (Acceleration = Force / Mass) would be more useful for striking the ball at higher ranges.

### Power Supply Convenience
A future iteration could make the design more compact and portable by replacing the usage of multiple power supplies (USB-C connector to the Pi + 12V external supply for the solenoid) with a single power supply (or 12V battery) with a voltage regulator to power both devices.

### Camera Feed Display
From all of our research, it does not seem like there is a way to add text or images on top of the Raspberry Pi camera's preview feed (though that seems like a really interesting project now!). However, if a future iteration of this project used a different video streaming platform, it would be useful to add a crosshair in the middle of the camera's feed to improve horizontal aiming.

### Target Detection and Selection for Automatic Horizontal Aiming
If only we had time to learn and implement a computer vision algorithm. Oh well. This feature idea would involve the program analyzing the camera's feed to detect cups, expose an interface for the user to select their target cup, and automatically aim the horizontal servo to target that cup. 

### 2D Aiming
Our aiming function is currently limited to targets that are on a similar plane to the ball cannon. Future iterations could allow a second dimension of targeting and aiming in hitting targets at a higher and lower elevation. However, for our data-and-interpolation-based approach of finding the proper angles to hit targets at different distances, adding a second dimension of aiming added unnecessary tedium that would not have fit within time constraints.