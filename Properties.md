description = Here goes the description for the info box of the body that you can access in map view.
radius = The radius (half of the body's diameter) of the body in meters.
mass =  The mass of the body (in kilograms?). You can use scientific notation here, in the following way: 1234567+e20
geeASL = The gravitational parameter at sea level in Gs. For Earth/Kerbin this would simply be 1.
rotates = A true/false statement that determines if the body rotates or not. In reality no celestial
body doesn't rotate, but in KSP the Sun, aka Kerbol, doesn't rotate.
These are things you can place in the properties block of a Kopernicus cfg.

description = Here goes the description for the info box of the body that you can access in map view.

radius = The radius (half of the body's diameter) of the body in meters.

mass =  The mass of the body (in kilograms?). You can use scientific notation here, in the following way: 1234567+e20

geeASL = The gravitational parameter at sea level in Gs. For Earth/Kerbin this would simply be 1.

rotates = A true/false statement that determines if the body rotates or not. In reality no celestial body doesn't rotate, but in KSP the Sun, aka Kerbol, doesn't rotate.

rotationPeriod = The period in seconds that the body needs to rotate around its axis one time.

initialRotation = The rotation in degrees (0-359) that the body starts at (clockwise).

tidallyLocked = A true/false statement that determines if the body is tidally locked to its parent. This means that it takes as long to rotate arounds its own axis as it does to make a full orbit around its parent. In real-life and KSP most (large) moons are tidally locked.

isHomeWorld = A true/false statement that determines if this is the body that houses KSC. For stability's sake I'd recommend to keep this at false for any bodies you add.

timewarpAltitudeLimits = An array of numbers that determines at which altitude above sealevel certain timewarp altitudes become available. 0 30000 30000 60000 100000 300000 600000 800000 means that 1x timewarp is available at 0 meters, 5x timewarp at 30000 meters all the way up to the max timewarp starting at 800000 meters.

sphereOfInfluence = In meters the sphere of influence of the body. This is generally determined by the GeeASL/Mass of the body, but in case you need it to be unrealistically big or small you can change it here.