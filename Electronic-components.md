# Preparations

## Solder microphone

Solder the pin strip (probably enclosed) to the microphone.

Result:

<img src="https://user-images.githubusercontent.com/46532815/185103169-48143527-d570-44e3-a9c3-44e75001ce46.JPG" height="500">


## Solder weight sensor

Solder the pin strip to the weight sensor on the side with 4 ports. On the side with 6 ports solder the wires of the straine gauge as follows:

* White -> A+
* Green -> A-
* Black -> E-
* Red -> E+

**Attention**: Depending on the actual straine gauge you use, maybe you have to use other connections. Our instructions are for the [Adafruit straine gauge (1 kg)](https://www.adafruit.com/product/4540).

## Attach camera to mount

1. Connect camera to flex cable
2. Put flex cable through hole in camera mount
3. Fixate camera with M2 bolts in mount

|Before|After|
|---|---|
|![Camera_1](https://user-images.githubusercontent.com/46532815/185102925-cbee068f-1a01-4aa0-b372-4c84af234ed4.JPG)|![Camera_2](https://user-images.githubusercontent.com/46532815/185102933-7ab383af-88c9-479a-9d85-38319ec9f577.JPG)|


# Raspberry Pi Wiring

## Raspberry Pi pins
![Raspberry Pi Pins](https://www.raspberrypi-spy.co.uk/wp-content/uploads/2012/06/Raspberry-Pi-GPIO-Header-with-Photo-768x512.png)

## Connections

![Raspberry Pi Wiring](https://user-images.githubusercontent.com/46532815/203110033-0c2290fc-0fe1-4678-b231-e262f7d97016.png)

&copy; Andreas Eilers

Please have a look below for more detailed descriptions of the wiring of the individual components.

## Camera
Connect the other side of the camera flex cable to the camera port on the Raspberry Pi.

## Scale

### 1. 
Material: M5 bolt

Bolt the strain gauge to the bottom panel. 


### 2.
Material: Spax 3 x 25

Screw the perch to the strain gauge.

Result of steps 1 and 2:

![Waage_attached](https://user-images.githubusercontent.com/46532815/185103398-1d2f4c39-12bc-4cff-88b3-54ae4b834d80.JPG)
 
### 3.
Material: 4 x 10 cm dupont cable

Connect the weight sensor to the Raspberry Pi as follows:

* VCC -> Port 2 (5V)
* SCK -> Port 16 (GPIO 23)
* DT -> Port 11 (GPIO 17)
* GND -> Port 20 (GND)

## DHT22 (Temperature and Humidity)
Material: 3 x 20 cm dupont cable

Connect the sensor to the Raspberry Pi as follows:

* "+" -> Port 1 (3.3 V)
* Out -> Port 36 (GPIO 16)
* "-" -> Port 9 (GND)

## Microphone
Material: 6 x 20 cm dupont cable

Connect the sensor to the Raspberry Pi as follows:

* SEL -> Port 39 (GND)
* LRCL -> Port 35 (GPIO 19)
* OUT -> Port 38 (GPIO 20)
* CLK -> Port 12 (GPIO 18)
* GND -> Port 30 (GND) 
* 3V -> Port 17 (3,3 V)

