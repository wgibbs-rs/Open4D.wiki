**This file contains code that may not be accurate. Those with knowledge of physics are encouraged to create an Issue to address any problems in this file.**


Similar to three-dimensional physics, 4D velocity is impacted by gravitational acceleration, friction, and impulse forces. This file will review the math behind translational velocity in Open4D, allowing others to review its correctness and learn about the calculations behind this library.

## Gravity

Gravitational acceleration works the same way as in high school kinematics.

$a\ =\ -9.80665$

To apply this acceleration, we multiply it by the time passed and add it to the velocity in the z direction. In 3D and 4D physics, the z-axis represent up and down, so we've continued this standard to our library.

$v\ ←\ v\ +\ a∆t$

## Friction

***Friction* has not yet been implemented.**

## Impulses

***Impulse* has not yet been implemented.**



