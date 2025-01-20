## **MOTOR SIZING **



| Dimension | In 'MM' | In 'CM' |
|-----------|---------|---------|
| LENGTH    | 240     | 24      |
| BREADTH   | 150     | 15      |
| HEIGHT    | 8       | 0.08    |


MASS = DENSITY * VOLUME
     = 1.18 * (24 * 15 * 0.08)
     = 1570g (OR) 1.570kg

HORIZONTAL FORCE = COEFFICIENT OF FRICTION * MASS * GRAVITY
                 = 0.8 * 9.8 * 1.570
                 = 12.3214N

TORQUE = RADIUS * HORIZONTAL FORCE
       = 0.5 * 12.3214
       = 2.4643

TORQUE * FACTOR OF SAFETY = 0.49 * 2.4643
                          = 3.694

DC MOTOR = 60 RPM

|------------------------------------------------------------------------------------------------------------------------------------------------|

MASS = 1.18 * 1.593
     = 1.88

HORIZONTAL FORCE = COEFFICIENT OF FRICTION * MASS * GRAVITY
                 = 0.8 * 9.8 * 1.88
                 = 14.7392

TORQUE = RADIUS * HORIZONTAL FORCE
       = 0.5 * 14.7392
       = 7.3696



TORQUE * FACTOR OF SAFETY = 0.49 * 7.3696
                          = 3.61 ~ 4


DC MOTOR = 30 RPM

|------------------------------------------------------------------------------------------------------------------------------------------------|

WE HAVE USED 3 MOTORS OF 60 RPM AND 1 MOTOR OF 30 RPM.

|--------------------------------------------------------------------------------------------------------------------------------------------------|

# **ADAPTER SELECTION ** FOR 60RPM MOTOR 

POWER = TORQUE * ANGULAR VELOCITY
      
ANGULAR VELOCITY = 2 * PI * RPM / 60
                 = 2 * PI * 60  / 60
                 = 6.28 RAD/S

POWER = 3.694 * 6.28
      = 23.198W

Current (A) = Power (W) / Voltage (V)
            = 23.198  / 12
            = 1.933 A

Therefore, you need a 12V power adapter capable of supplying at least 1.933A

|---------------------------------------------------------------------------------------------------------------------------------------------------|

# **ADAPTER SELECTION ** FOR 30RPM MOTOR 

POWER = TORQUE * ANGULAR VELOCITY

ANGULAR VELOCITY = 2 * PI * RPM / 60
                 = 2 * PI * 30 / 60
                 = 3.14 RAD/S

POWER = 4 * 3.14
      = 12.56W

Current (A) = Power (W) / Voltage (V)
            = 12.56 / 12
            = 1.0466 A

Therefore, you need a 12V power adapter capable of supplying at least 1.0466A

|------------------------------------------------------------------------------------------------------------------------|







