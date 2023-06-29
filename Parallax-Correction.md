Description of the component for calculating the parallax correction:

The component for solving the torpedo triangle mathematically models the ideal situation, when the torpedo aiming device is located at the same place as the torpedo tube, and the torpedo after leaving the tube runs a straight course.

In the case of the U-Boat this is not true – the aiming device is located some distance from the torpedo tubes (on type VII U-Boats this distance is ~28 meters). That means, that the target bearing taken at the torpedo tube is different from the bearing taken at the aiming device. Likewise the angle on the bow – observed from the torpedo tube is different than the one observed at the aiming device.

The difference in the target bearings and angles on the bow observed at the torpedo tubes and at aiming device

Drawing 7. The difference in the target bearings and angles on the bow observed at the torpedo tubes and at the aiming device

Moreover, when the torpedo turns after leaving the tube, it runs on a track that is parallel to the line which connects the torpedo tube with the impact angle. This actual track is displaced by the value which depends on the turn angle (gyro angle ρ).

The displacement of the torpedo track resulting from the torpedo turn

Drawing 8. The displacement of the torpedo track resulting from the torpedo turn

These two effects require taking into account some correction while solving the torpedo triangle. This correction is called the parallax correction δ (Germ. Winkelparalaxverbesserung). The torpedo triangle with the parallax correction is based on the so called equivalent point of fire (Germ. ideeller Torpedoeintrittsort).

The torpedo triangle based on the equivalent point of fire

Drawing 9. The torpedo triangle based on the equivalent point of fire

The equivalent point of fire was located at the prolongation of the torpedo track, at a distance equal to the sum of the initial straight torpedo run and the length of the arc, from the point A where the turn ended. In other words, the length of the section E1A is equal to the length of the section EA. The concept of the equivalent point of fire results from the fact that the distance between this point and the point where the turn ended is the same as the distance between the torpedo tube and the point where the turn ended. That means, that both segments can be traveled by the torpedo in the same time. The location of the equivalent point of fire E1 depends on the gyro angle ρ.

In the general case, the parallax correction δ depends on three variables: target bearing ω, distance to the target E at the moment of torpedo launch and the gyro angle ρ:

δ = f(ρ, ω, E)

To solve the torpedo triangle based on the equivalent point of fire the angle on the bow γ1 (as observed from the equivalent point of fire), is used which is the angle on the bow γ1 (as observed from the aiming device) modified with the parallax correction δ:

γ = γ1 + δ

In other words, the angle on the bow γ1 is the angle observed from the equivalent point of fire, and the difference between the angles observed from the equivalent point of fire and the aiming device is the parallax correction.

The parallax correction δ is entered into the component for solving the torpedo triangle indirectly.

The angle on the bow γ1 (as observed at the aiming device) is visible on the dial and is strictly dependent on the angles α and β (where the angle β is in turn dependent along with the others on the angle α). As mentioned before, the angle on the bow is calculated as the sum of the deflection angle β (which depends on the angle α) and torpedo impact angle α. To this sum the additional component parallax correction δ is introduced – so the sum of the angles (that is angle on the bow γ1 as observed from the aiming device) is changed by the value δ. To adjust the value of the angle on the bow to the real value, the operator turns the knob of the torpedo impact angle by small amounts, changing slightly the deflection angle β. The deflection angle was added to the parallax correction δ and impact angle α, resulting in the angle on the bow γ1 (as observed from the aiming device) – but calculated with the parallax correction taken into account (this correction was taken into account by changing the impact angle). 

The component for solving the torpedo triangle with parallax correction taken into account

Drawing 10. The component for solving the torpedo triangle with parallax correction taken into account [1]

Of course, the parallax correction depends (as mentioned before) on (among others) the gyro angle ρ, which in turn depends on the deflection angle β. In connection with the fact that to calculate the deflection angle parallax correction is needed, it is obvious that the solution of this problem requires solving a system of two (implicit) equations. This complex mathematical problem resulted in the firing of gyro-angled torpedoes becoming common after developing the suitable calculating devices (by the German, Japanese, and American navies). On the other hand, in the navies which did not acquire such devices (among others the British, Polish and Russian Navies) – despite having the technical possibility of launching gyro-angle torpedoes – the straight-runners were used (without gyro angle).

Calculating the parallax correction δ was done based on the location of the equivalent point of fire. The Cartesian coordinates of this point (relative to the aiming device) depend on the gyro angle ρ and can be easily determined analytically. There is only the need to know the length of the torpedo initial straight run, torpedo turn radius (for German torpedoes G7a and G7e these values were 9.5 m and 95 m respectively) and the distance between the torpedo tube and the aiming device (in the case of type VIIC U-Boats this was ~27 m). These coordinates can be expressed by the following formulas (for gyro angle in the range 0-90°):

x0 = 27 + 9,5 + 95 * sin ρ – (ρ * 95 + 9,5) * cos ρ

y0 = 95 * (1 - cos ρ) – (ρ * 95 + 9,5) * sin ρ

(the angle ρ not being the argument of the trigonometric function has to be given in radians)

The location of the equivalent point of fire for the gyro angle ρ in range 0-90°

Drawing 11. The location of the equivalent point of fire for the gyro angle ρ in the range 0-90°

For the given value of the gyro angle ρ, the location of the equivalent point of fire in relation to the aiming device can be expressed by polar coordinates: X(ρ) – distance between the aiming device and the equivalent point of fire, θ(ρ) – angle between the diametrical line of the U-Boats and the line connecting the aiming device and equivalent point of fire. 

The polar coordinates of the equivalent point of fire

Drawing 12. The polar coordinates of the equivalent point of fire

The polar coordinates X(ρ) and θ(ρ) can be expressed by the Cartesian coordinates:

X(ρ)=x02+y02−−−−−−−√2
tgθ(ρ)=y0x0
that is:

θ(ρ)=arctgy0x0
Applying the law of sines to the triangle presented on the drawing below, we get:

sin(ω+θ(ρ)+δ)E=sinδX(ρ)
where E means the distance to the target at the moment of torpedo launch (measured from the aiming device).

The relation between the parallax correction and the location of the equivalent point of fire

Drawing 13. The relationship between the parallax correction and the location of the equivalent point of fire

The formula above can be converted to the following:

sinδ=X(ρ)∗sin(ω+δ+θ(ρ))E
Because in practice, the value of the parallax correction δ reaches a maximum of 25°, the following approximation can be done:

sinδ=δ
(for the angles in the range 0 – 25°, the sinus of this angle is approximately equal to this angle expressed in radians).

So finally we get:

δ=X(ρ)∗sin(ω+δ+θ(ρ))E
The solution to this implicit equation is determined by the component for calculating the parallax correction.

The component for calculating the parallax correction Drawing 14. The component for calculating the parallax correction [1]

From the above diagram it seems that the component for calculating the parallax correction consists of one 2-dimensional cam, two 3-dimensional cams and a comparator (which controls the electric motor), that is integrated with the compound dial.

The exact implementation of this component is not known, but it seems, that the 2-dimensional cam (whose input value is the gyro angle) is a double cam that generates a pair of output values – the polar coordinates of the equivalent point of fire (its function can be interpreted as a table of pre-calculated values).

The first 3-dimensional cam indicated on the diagram is – most likely - a set of two 3-dimensional cams, one of them receives values (ω + δ) and θ(ρ) and generates the value sin (ω + δ + θ(ρ)), while the other – receiving the output value of the first cam and value X(ρ) implements the function:

g(ρ,ω+δ)=X(ρ)∗sin(ω+δ+θ(ρ))
The second 3-dimensional cam indicated on the diagram receives as input the value generated by the first 3-dimensional cam (or most likely by a set of two cams, as described before) and the logarithm of the distance to the target. This cam implements the function:

h(g(ρ,ω+δ),E)=g(ρ,ω+δ)E
that is:

h(ρ,ω+δ,E)=X(ρ)∗sin(ω+δ+θ(ρ))E
The output value h(ρ, ω + δ, E) is compared by the comparator with the value δ (the same which is received by the first 3-dimensional cam) and the following equation is implemented:

δ=X(ρ)∗sin(ω+δ+θ(ρ))E
which was the basis of our consideration of the operating principle of the component for calculating the parallax correction.

The error signal generated by the comparator controls the electric motor that turns the shaft responsible for setting the value of the parallax correction δ. The whole component in the feed-back loop tries to equalize the left and right side of the equation – that is tries to solve it.

The current value of the left and right side of the equation is shown at the compound dial (one pointer rotating around the dial edge and second dial rotating around the center axis).

In case of damage to the electrical subsystems of the calculator, manual operation is possible by means of the knob coupled (through the differential gear) with the shaft responsible for setting the parallax correction δ. In such a case, the operator observers the pointers at the dial and by turning the knob, tries to match their positions. 

The knob (27) and dial (24b) of the parallax correction and parallax switch (28)

Photo 8. The knob (27) and dial (24b) of the parallax correction and parallax switch (28) 

The component for calculating the parallax correction

Photo 9. The component for calculating the parallax correction
(24b) parallax correction dial, (25) motor of the component for calculating the parallax correction

It should be noted that one of the input values for the second 3-dimensional cam is the logarithm of the distance E to the target. This logarithm is the side effect of the simplification of the calculator in some other place – the component for calculating the torpedo salvo spread angle. In that component – instead dividing two values – the difference of two logarithms was used. That's why the logarithm of the distance to the target is passed to the component for calculating the parallax correction. Again – it is not clear how it is implemented – most likely the function implemented by the second 3-dimensional cam is compound also from the exponential function (that is inverse function to the logarithm) to get plain distance.

For any gyro angles entered in the torpedo loaded into stern tube, the Cartesian coordinate x0 of the equivalent point of fire is negative. That means, that polar coordinate θ(ρ) has the opposite sign relative to the value for the same gyro angle set on the bow tubes. To keep the calculations correct, the sign of the calculated parallax correction δ has to be reversed. It was done by means an additional pair of gears with the ratio 1:-1, which were coupled into the circuit by means of the parallax switch (Parallax Vorn/Acht). This switch had to be set in the correct position depending on the torpedo tubes used (bow or stern).