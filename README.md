
MCT 423 Exercise: Push Button LED Control (Arduino Uno & ESP32)
by Mark David Rimamkanati - U23MTE1001

This repository contains the Arduino Uno and ESP32 implementations and working demonstration for the MCT 423 push-button LED control exercise.

Overview
Both sketches configure a digital input pin with an internal pull-up resistor (INPUT_PULLUP) to read a tactile push button and drive an external LED. Pressing the button pulls the input pin LOW and turns the LED HIGH; releasing the button returns the pin to HIGH and turns the LED LOW.

Pin Configurations & Wiring

1. Arduino Uno (Wokwi Exercise)
Component: Red LED | Arduino Pin: Pin 5 | Connection Details: Pin 5 -> Current-limiting resistor -> LED Anode (+); LED Cathode (-) -> GND
Component: Push Button | Arduino Pin: Pin 3 | Connection Details: One terminal -> Pin 3 (INPUT_PULLUP); opposite terminal -> GND
2. ESP32 Equivalent
Component: Red LED | ESP32 Pin: GPIO 18 | Connection Details: GPIO 18 -> Current-limiting resistor (220 to 330 ohms) -> LED Anode (+); LED Cathode (-) -> GND
Component: Push Button | ESP32 Pin: GPIO 19 | Connection Details: One terminal -> GPIO 19 (INPUT_PULLUP); opposite terminal -> GND

Repository Contents:
arduino & ESP code, arduino & ESP circuit screenshots, 
demo.mp4- Video demonstration showing the circuit working.
