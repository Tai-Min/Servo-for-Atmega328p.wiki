## Servo()
Initialize Timer/Counter1

## ~Servo()
Destroy servo and free slot in interrupt routine

## static void ISRpulse()
sends pulse for next queued servo in interrupt routine <br>
**Do not call this function outside of ISR(TIMER1_COMPB_vect) interrupt routine**

## static void ISRreset()
prepare class for next Timer1 cycle <br>
**Do not call this function outside of ISR(TIMER1_COMPA_vect) interrupt routine**

## bool activate(int pin)
activate servo and queue it in interrupt routine <br><br>
**parameters**
* **int pin:** pin with attached servo (2 - 13 for Arduino with 328p processor or when working with 328p pinout use enum PIN for convenience)

**return value**
* **true:** if servo has been activated
* **false:** if pin is out of 2 - 13 scope **OR** 6 servo limit has been reached **OR** another servo uses same pin

## void deactivate()
deactivate servo and free slot in interrupt routine

## void setMinAngle(int angle)
set minimal angle your servo is capable of <br><br>
**parameters**
* **int angle:** minimal angle for your servo in degrees

## void setMaxAngle(int angle)
set maximal angle your servo is capable of <br><br>
**parameters**
* **int angle:** maximal angle for your servo in degrees

## void setMinPulse(int pulse)
set pulse for minimal angle your servo is capable of <br><br>
**parameters**
* **int pulse:** pulse for minimal angle for your servo in microseconds

## void setMaxPulse(int pulse)
set pulse for maximal angle your servo is capable of <br><br>
**parameters**
* **int pulse:** pulse for maximal angle for your servo in microseconds

## void setUsableMinAngle(int angle)
set minimal degree you **want** your servo to move to  <br><br>
**parameters**
* **int angle:** minimal angle for your servo in degrees

## void setUsableMaxAngle(int angle)
set maximal degree you **want** your servo to move to  <br><br>
**parameters**
* **int angle:** maximal angle for your servo in degrees

## void setUsableMinPulse(int pulse)
set pulse for minimal degree you **want** your servo to move to <br><br>
**parameters**
* **int pulse:** pulse for minimal angle for your servo in microseconds

## void setUsableMaxPulse(int pulse)
set pulse for maximal degree you **want** your servo to move to <br><br>
**parameters**
* **int pulse:** pulse for maximal angle for your servo in microseconds

## void setAngle(int angle)
move your servo to specified angle<br><br>
**parameters**
* **int angle:** angle to move to, when out of usable min/max boundaries angle will be set to closest usable value

## void setPulse(int pulse)
move your servo to angle that matches given pulse<br><br>
**parameters**
* **int pulse:** pulse for angle to move to, when out of usable min/max boundaries pulse will be set to closest usable value

## static int getServoNumber()
**return value**
* number of active servos (0 - 6)

## int getServoIndex()
**return value**
* index of selected servo (0 - 5)

## int getPin()
**return value**
* pin of selected servo

## int getMinAngle()


int getMaxAngle();
int getMinPulse();
int getMaxPulse();
int getUsableMinAngle();
int getUsableMaxAngle();
int getUsableMinPulse();
int getUsableMaxPulse();
int getAngle();
int getPulse();  