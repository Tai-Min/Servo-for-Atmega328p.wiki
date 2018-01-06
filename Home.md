# protected

## methods

### int pulseToAngle(int pulse)
converts pulse to corresponding angle <br><br>
**parameters**
* **int pulse:** pulse to convert in microseconds

**return value**
* angle corresponding to given pulse 
***

### int angleToPulse(int angle)
converts angle to corresponding pulse <br><br>
**parameters**
* **int angle:** angle to convert in degrees

**return value**
* pulse corresponding to given angle
***

# public

## enumerators

### enum atmega328p <br>
      _PD0 = 0
      _PD1 = 1
      _PD2 = 2
      _PD3 = 3
      _PD4 = 4
      _PD5 = 5
      _PD6 = 6
      _PD7 = 7
      _PB0 = 8
      _PB1 = 9
      _PB2 = 10
      _PB3 = 11
      _PB4 = 12
      _PB5 = 13
***
## methods

### Servo()
Initialize Timer/Counter1
***

### ~Servo()
Destroy servo and free slot in interrupt routine
***

### static void ISRpulse()
sends pulse for next queued servo in interrupt routine <br>
**Do not call this function outside of ISR(TIMER1_COMPB_vect) interrupt routine**
***

### static void ISRreset()
prepare class for next Timer1 cycle <br>
**Do not call this function outside of ISR(TIMER1_COMPA_vect) interrupt routine**
***

### bool activate(int pin)
activate servo and queue it in interrupt routine <br><br>
**parameters**
* **int pin:** pin with attached servo (0 - 13 for Arduino Uno pinout or when working with Atmega328p pinout use enum [atmega328p](https://github.com/Tai-Min/Servo-for-Atmega328p/wiki#enum-atmega328p-) for convenience)
***

**return value**
* **true:** if servo has been activated
* **false:** if pin is not between 0 - 13 **OR** 6 servo limit has been reached **OR** another servo uses given pin
***

### void deactivate()
deactivate servo and free slot in interrupt routine
***

### void setMinAngle(int angle)
set minimum angle servo is capable of <br><br>
**parameters**
* **int angle:** minimum angle for servo in degrees
***

### void setMaxAngle(int angle)
set maximum angle servo is capable of <br><br>
**parameters**
* **int angle:** maximum angle for servo in degrees
***

### void setMinPulse(int pulse)
set pulse for minimum angle servo is capable of <br><br>
**parameters**
* **int pulse:** pulse for minimum angle for servo in microseconds
***

### void setMaxPulse(int pulse)
set pulse for maximum angle servo is capable of <br><br>
**parameters**
* **int pulse:** pulse for maximum angle for servo in microseconds
***

### void setUsableMinAngle(int angle)
set minimum degree you **want** servo to move to  <br><br>
**parameters**
* **int angle:** minimum angle for servo in degrees
***

### void setUsableMaxAngle(int angle)
set maximum degree you **want** servo to move to  <br><br>
**parameters**
* **int angle:** maximum angle for servo in degrees
***

### void setUsableMinPulse(int pulse)
set pulse for minimum degree you **want** servo to move to <br><br>
**parameters**
* **int pulse:** pulse for minimum angle for servo in microseconds
***

### void setUsableMaxPulse(int pulse)
set pulse for maximum degree you **want** servo to move to <br><br>
**parameters**
* **int pulse:** pulse for maximum angle for servo in microseconds
***

### void setAngle(int angle)
move servo to specified angle<br><br>
**parameters**
* **int angle:** angle to move to, when out of usable min/max boundaries angle will be set to closest usable value
***

### void setPulse(int pulse)
move servo to angle that matches given pulse<br><br>
**parameters**
* **int pulse:** pulse for angle to move to, when out of usable min/max boundaries pulse will be set to closest usable value
***

### static int getServoNumber()
**return value**
* number of active servos (0 - 6)
***

### int getServoIndex()
**return value**
* index of selected servo (0 - 5)
***

### int getPin()
**return value**
* pin of selected servo
***

### int getMinAngle()
**return value**
* minimum angle servo is capable of
***

### int getMaxAngle()
**return value**
* maximum angle servo is capable of
***

### int getMinPulse()
**return value**
* pulse for minimum angle servo is capable of
***

### int getMaxPulse()
**return value**
* pulse for maximum angle servo is capable of
***

### int getUsableMinAngle()
**return value**
* usable minimum angle of servo
***

### int getUsableMaxAngle()
**return value**
* usable maximum angle of servo
***

### int getUsableMinPulse()
**return value**
* pulse for usable minimum angle of servo
***

### int getUsableMaxPulse()
**return value**
* pulse for usable maximum angle of servo
***

### int getAngle()
**return value**
* current angle of servo
***

### int getPulse()
**return value**
* pulse for current angle of servo
***