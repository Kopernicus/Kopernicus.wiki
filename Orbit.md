##Example:

        Orbit
        {
            referenceBody = Sun
            color = 0.7,0.7,0.7,1
            mode = 1
            inclination = 1
            eccentricity = 0
            semiMajorAxis = 2620000000000
            longitudeOfAscendingNode = 40
            argumentOfPeriapsis = 10
            meanAnomalyAtEpoch = 0
            epoch = 30000000000000
        }
  

The Orbit node goes in the Body node.   
* referenceBody is what the object orbits. put in its name exactly as it is spelled.   
* color is the color of the orbit. it is a RGBA value, meaning the 1st number is how much red, 2nd is how much green, and 3rd is how much blue. the fourth value is how opaque the orbit appears, and it is 1 for every stock planet. each number is a value between 0 and 1 and reflects between 0 and 100%. searching RGB color picker in google gives several sites to allow you to visualise this.  
* inclination is how tilted the orbit is above the reference plane, in degrees. 0-90 is prograde, 90-180 is retrograde. Generally stay near 0 degrees. Negative numbers or values greater than 180 are unneccessary.
* eccentricity is the difference between your planets apoapsis and periapsis. it is a value between 0 and 1 where 0 is circular, 1 is a parabola. Planets won't be more than about 0.3, usually much closer to 0.
* semiMajorAxis is the average altitude of the planet above its referencebody's center (apoapsis+periapsis/2). For a circular orbit, this is the orbit radius.   
* longitudeOfAscendingNode is where the orbit ascends above the reference plane. This is what makes two polar orbits that are at 90 degrees to each other different. 0-360. Essentially, the angles of inclination and longitudeOfAscendingNode will define the plane of the orbit. 
* argumentOfPeriapsis: Angle around the orbit where the periapsis will occur. 0-360. Important for eccentric orbits.
* meanAnomalyAtEpoch and epoch both say where the planet is on day 0. Position on the orbit where the planet actually is at the epoch, in radians. 0-2pi.
* meanAnomalyAtEpochD = meanAnomalyAtEpoch in degrees. 0-360.  Chose EITHER ..AtEpoch OR ...AtEpochD
* epoch = Time in seconds since the beginning of the space program that we use to reference MeanAnomaly. (In general, the epoch is the date and time that the measurements of an orbit are made)

NOTE: Hyperedit uses these same values. simply move your planet around with it and copy the values out of its "complex" tab into their respective feilds in the config. beware of SOI's changing size when they reload to adjust for the new position.