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

### bool activate(int pin, int angle)
Activate servo, set it to given angle and queue it in interrupt routine <br><br>
**parameters**
* **int pin:** pin with attached servo (0 - 13 for Arduino Uno pinout)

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

### void setMinAngle(int angle)
Set minimum angle servo is capable of. <br><br>
**parameters**
* **int angle:** minimum angle for servo in degrees
***

### void setMaxAngle(int angle)
Set maximum angle servo is capable of. <br><br>
**parameters**
* **int angle:** maximum angle for servo in degrees
***

### void setMinPulse(int pulse)
Set pulse for minimum angle servo is capable of. <br><br>
**parameters**
* **int pulse:** pulse for minimum angle for servo in microseconds
***

### void setMaxPulse(int pulse)
Set pulse for maximum angle servo is capable of. <br><br>
**parameters**
* **int pulse:** pulse for maximum angle for servo in microseconds
***

### void setUsableMinAngle(int angle)
Set minimum degree you **want** your servo to move to.  <br><br>
**parameters**
* **int angle:** minimum angle for servo in degrees
***

### void setUsableMaxAngle(int angle)
Set maximum degree you **want** your servo to move to.  <br><br>
**parameters**
* **int angle:** maximum angle for servo in degrees
***

### void setAngle(int angle)
Move servo to specified angle.<br><br>
**parameters**
* **int angle:** angle to move to, when out of usable min/max boundaries angle will be set to closest usable value
***

### static uint8_t getServoNumber()
**return value**
* number of active servos (0 - 12)
***

### int8_t getPin()
**return value**
* pin of selected servo
* **-1** if servo is not active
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