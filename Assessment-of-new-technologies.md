 ##Hardware development platform

### Actuators
>AC motors   
* Rarely used on mobile robots due to power requirements
* It is polarized (current cannot be reversed).

>DC motors
* As it is polarized, speed variation can be accomplished
* High starting torque
* Quick starting, stopping, reversing and acceleration

>Brushless motors(BLDC)
* Unidirectional torque
* Increased efficiency
* Reliability
* Longer life span
* No sparking and less noise
* More torque per weight

>Servo motors
* Increased installed cost
* Excessive current may cause partial demagnetization of motor.
* Poor thermal performance

>Stepper motors
* Hardly it runs at higher speed
* If not controlled properly, it can cause resonance vibration

###Wheels:

> All terrain 
* Standard wheels
* Omni-direction wheels
* Swedish wheels
* Ball/ spherical wheels
* Castor wheels


###Drive mechanism:

>Traction drive
* Complicated design to implement
* May cause slippage.
* High cost


>Rocker-bogie
* Difficult to pick up speed on uneven ground
* Can’t be used for high speed wheels.
* Uneven suspension


>Standard four wheel drive 
* Easy to implement and affordable.
* Omni-directional drive- Complex and tricky to control
* Not suitable for our application


>Omni-directional drive
* Complex and tricky to control
* Not suitable for our application


###Power supply:

>Lead acid battery- Inexpensive, rechargeable


>(24V) DC power supply


>Lithium-ion (Li-ion)
* High energy capacity
* Most advanced for portable power supply
* High current output capabilities
* Lower energy density but are intrinsically non- combustible.
* Fast and efficient charging and extended cycle life
* Less maintenance requirement


>Ni-Cd (Nickel-cadmium)


###Localization and mapping approach:
>ROS, Rvi 3, Gazebo (if point to point value is given)

###Error measurement and reduction algorithm:

####>Kalman filter:
This is generally used algorithm to keep track of the estimated state of 
the system and uncertainty of the estimate.
This measures inaccuracies and generates unknown variables using
 mathematical theorems.(Bayesian inference, joint probability distribution)
This can be implemented only if the system is linear.


####>Extended Kalman filter:
This works similar to Kalman filter, but is extended to implement of 
nonlinear systems also.This is the extended version of Kalman filter.


####>Double exponential smoothing:
This is a competitive alternative to KF/EKF, and is 135 times faster as it 
uses simple mathematical techniques.This is not as accurate as KF/EKF and hence 
is not commonly used comparatively.














