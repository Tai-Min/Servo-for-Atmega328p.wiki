# public
## methods

### Servo()
Class constructor.
***

### ~Servo()
Destroy servo and free slot in interrupt routine.
***

### static void init()
Initialize timer1.
***

### static void ISRpulseA()
Sends pulse for next queued servo in interrupt routine. <br>
**Do not call this function outside of ISR(TIMER1_COMPA_vect) interrupt routine.**
***

### static void ISRpulseB()
Sends pulse for next queued servo in interrupt routine. <br>
**Do not call this function outside of ISR(TIMER1_COMPB_vect) interrupt routine.**
***

### bool activate(int8_t pin, int16_t angle)
Activate servo, set it to given angle and queue it in interrupt routine <br><br>
**parameters**
* **int8_t pin:** pin with attached servo (0 - 13 for Arduino Uno pinout)
* **int16_t angle:** angle to set servo to after activation

**return value**
* **true:** if servo has been activated
* **false:** if pin is not between 0 - 13 **OR** 12 servo limit has been reached **OR** another servo uses given pin **OR** servo is already active.
***

### void deactivate()
Deactivate servo and free slot in interrupt routine.
***

### bool isActive()
Returns whether servo is active. <br><br>
**return value**
* **true:** if servo is activated
* **false:** if servo is not active
***

### void setMinAngle(int16_t angle)
Set minimum angle servo is capable of. <br><br>
**parameters**
* **int16_t angle:** minimum angle for servo in degrees
***

### void setMaxAngle(int16_t angle)
Set maximum angle servo is capable of. <br><br>
**parameters**
* **int16_t angle:** maximum angle for servo in degrees
***

### void setMinPulse(uint16_t pulse)
Set pulse for minimum angle servo is capable of. <br><br>
**parameters**
* **uint16_t pulse:** pulse for minimum angle for servo in microseconds
***

### void setMaxPulse(uint16_t pulse)
Set pulse for maximum angle servo is capable of. <br><br>
**parameters**
* **uint16_t pulse:** pulse for maximum angle for servo in microseconds
***

### void setUsableMinAngle(int16_t angle)
Set minimum degree you **want** your servo to move to.  <br><br>
**parameters**
* **int16_t angle:** minimum angle for servo in degrees
***

### void setUsableMaxAngle(int16_t angle)
Set maximum degree you **want** your servo to move to.  <br><br>
**parameters**
* **int16_t angle:** maximum angle for servo in degrees
***

### void setAngle(int16_t angle)
Move servo to specified angle.<br><br>
**parameters**
* **int16_t angle:** angle to move to, when out of usable min/max/usableMin/usableMax boundaries, nothing will happen
***

### static uint8_t getServoNumber()
**return value**
* number of active servos (0 - 12)
***

### int8_t getPin()
**return value**
* pin of selected servo
* **-1:** if servo is not active
***

### int16_t getMinAngle()
**return value**
* minimum angle servo is capable of
***

### int16_t getMaxAngle()
**return value**
* maximum angle servo is capable of
***

### uint16_t getMinPulse()
**return value**
* pulse for minimum angle servo is capable of
***

### uint16_t getMaxPulse()
**return value**
* pulse for maximum angle servo is capable of
***

### int16_t getUsableMinAngle()
**return value**
* usable minimum angle of servo
***

### int16_t getUsableMaxAngle()
**return value**
* usable maximum angle of servo
***

### int16_t getAngle()
**return value**
* current angle of servo
***

### uint16_t getPulse()
**return value**
* current pulse of servo
***