The component used to solve the torpedo triangle mathematically represents an ideal scenario where the torpedo aiming device is located at the same position as the torpedo tube, and the torpedo travels in a straight line after leaving the tube.

However, in the case of U-Boats, this ideal situation does not hold true. The aiming device is situated at a distance from the torpedo tubes (approximately 28 meters in the case of type VII U-Boats). As a result, the target bearing observed at the torpedo tube differs from the bearing observed at the aiming device. Similarly, the angle on the bow observed from the torpedo tube is different from the one observed at the aiming device.

Additionally, when the torpedo changes direction after leaving the tube, it follows a path parallel to the line connecting the torpedo tube with the impact angle. The actual track of the torpedo is displaced, and the displacement depends on the turn angle (gyro angle ρ).

To account for these two effects, a correction called the parallax correction δ (also known as Winkelparalaxverbesserung in German) needs to be considered when solving the torpedo triangle. The torpedo triangle with the parallax correction is based on the concept of the equivalent point of fire (ideeller Torpedoeintrittsort in German).

The equivalent point of fire is located on the extension of the torpedo track, at a distance equal to the sum of the initial straight run of the torpedo and the length of the arc from the point where the turn ends (point A). In other words, the length of section E1A is equal to the length of section EA. The equivalent point of fire's location, denoted as E1, depends on the gyro angle ρ.

In general, the parallax correction δ depends on three variables: the target bearing ω, the distance to the target E at the moment of torpedo launch, and the gyro angle ρ. It can be expressed as δ = f(ρ, ω, E).

To solve the torpedo triangle based on the equivalent point of fire, the angle on the bow γ1 (observed from the equivalent point of fire) is utilized. This angle is obtained by modifying the angle on the bow γ1 (observed from the aiming device) with the parallax correction δ: γ = γ1 + δ. In simpler terms, γ1 represents the angle observed from the equivalent point of fire, and the difference between the angles observed from the equivalent point of fire and the aiming device is the parallax correction.

The parallax correction δ is indirectly incorporated into the component used to solve the torpedo triangle.

The angle on the bow γ1 (observed at the aiming device) is visible on the dial and is strictly dependent on the angles α and β. The angle β is determined by α and other factors. As mentioned earlier, the angle on the bow is calculated by summing the deflection angle β (which depends on α) and the torpedo impact angle α. The parallax correction δ is then introduced to this sum, thereby modifying the overall angle on the bow γ1 observed from the aiming device. To obtain the actual angle on the bow, the operator adjusts the torpedo impact angle by small increments, consequently slightly altering the deflection angle β. By adding the deflection angle to the parallax correction δ and impact angle α, the angle on the bow γ1 (observed from the aiming device) is calculated, taking the parallax correction into account.

The component used to solve the torpedo triangle incorporates the parallax correction to provide accurate results.

Calculating the parallax correction δ involves determining the location of the equivalent point of fire. The Cartesian coordinates of this point (relative to the aiming device) can be easily analytically determined based on the gyro angle ρ. The required information includes the length of the initial straight run of the torpedo, the torpedo's turn radius (9.5 meters for German torpedoes G7a and G7e), and the distance between the torpedo tube and the aiming device (approximately 27 meters for type VIIC U-Boats). These coordinates can be expressed using the following formulas for gyro angles ranging from 0 to 90 degrees.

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