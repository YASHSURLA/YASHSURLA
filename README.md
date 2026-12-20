![S. Yashwant — Embedded systems and IoT](scope.gif)

I'm **Yashwant**, a B.Tech student in Electronics and Communication Engineering. I’m learning C++ by building devices that sense movement, read soil moisture and respond to hand gestures.

![C++](cpp.svg) ![ESP32](esp32.svg) ![ESP8266](esp8266.svg) ![Arduino](arduino.svg) ![Blynk](blynk.svg)

## On my workbench

### Fall detection · ESP32
I’m exploring how to use an MPU6050 motion sensor to flag a possible fall and send an alert through Blynk. The tricky part is telling a fall apart from everyday movements like sitting down quickly.

### Gesture glove · Arduino Uno
Four flex sensors measure finger bends, while an MPU6050 tracks hand movement. My goal is to map a small set of gestures to spoken phrases and send the gesture data over Bluetooth.

### Automatic watering · ESP8266
A soil moisture sensor provides the input for a relay-controlled pump. I’m interested in how to keep the pump from switching on and off when the sensor reading hovers around the threshold.

## What I’m learning next

My next C++ exercise is to write a pump controller with separate start and stop thresholds. I’ll test it with a sequence of simulated moisture readings before connecting the pump.
