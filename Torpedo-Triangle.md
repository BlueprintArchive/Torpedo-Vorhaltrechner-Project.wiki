Description of the component for solving the torpedo triangle:

The component for solving the torpedo triangle calculated the deflection angle β from the following values: torpedo impact angle α and the quotient of the target and torpedo speed vgvt
. Additional output from this component was used for calculating the maximum distance to the target emax at the moment of the torpedo launch.

Component for solving the torpedo triangle – the view after removing the front cover

Photo 3. Component for solving the torpedo triangle – the view after removing the front cover
(7) target speed dial, (14) angle on the bow dial, (32) deflection angle dial

Component for solving the torpedo triangle – the view of the front cover

Photo 4. Component for solving the torpedo triangle – view of the front cover
(6) target speed knob, (7) target speed dial, (8) torpedo speed knob,
(9) torpedo speed indicator, (14) angle on the bow dial, (32) deflection angle dial

The torpedo speed vt and quotient of the target and torpedo speed vgvt
 was entered by means of the knobs.

In the early versions of the calculator, the torpedo speed knob could be set only in three positions (30, 40, or 44 knots – the speed of the steam torpedoes G7a then in service could be set to these values, while the electric torpedoes G7e could cruise only at the speed of 30 knots). The quotient vgvt
 and the torpedo speed vt were given as inputs of the multiplier unit ([rack type](http://youtu.be/tS7rOP4N5Q0?t=35m50s)), which calculated the target speed vg indicated by the dial. After setting the desired torpedo speed, the operator turned the knob responsible for setting the quotient of the target and torpedo speed, to make the pointer of the target speed dial show the correct value.

Thereby, instead of using the complex dividing unit for calculating the quotient, the much simpler multiplier unit could be used.

In the later version of the calculator, the target and torpedo speed were shown by the compound dial. The torpedo speed could be set to any value in the range 10 to 46 knots. This was due to adjusting the calculator’s construction for usage with the LUT and acoustic G7e torpedoes. 

Knobs and dials of the target and torpedo speed in the early version of the calculator

Photo 5. Knobs and dials of the target and torpedo speed in the early version of the calculator 

Knobs and dials of the target and torpedo speed in the late version of the calculator

Photo 6. Knobs and dials of the target and torpedo speed in the later version of the calculator

 The principle of the calculating the quotient vg/vt in the early version of the calculator

Drawing 2. The principle of calculating the quotient vgvt
 in the early version of the calculator

 The principle of the calculating the quotient vg/vt in the late version of the calculator

Drawing 3. The principle of calculating the quotient vgvt
 in the later version of the calculator

The angle on the bow was entered indirectly – the torpedo impact angle α was entered by means of the knob and then was passed to the component for solving the torpedo triangle. The torpedo impact angle α was simultaneously added to the deflection angle β (calculated from the current torpedo impact angle α and the quotient of the target and torpedo speed vgvt
) resulting finally in the calculated angle on the bow γ being shown on the angle on the bow dial (the calculation was based on the principle that that the sum of the three angles in the triangle: α , β and γ is constant and equal to 180°). 

Component for solving the torpedo triangle

Drawing 4. Component for solving the torpedo triangle [1]

The component for solving the torpedo triangle calculated the deflection angle β – that is angle between the target bearing line and torpedo course. This angle was shown on the dial (with the scale in the range of 150°, but the dial was divided into two parts: 75° for port and 75° for starboard).

It should be noted, that in the torpedo calculator from U 995, this dial is fitted with a scale in the range of 360°, (divided into two parts: 180° for port and starboard). This is because in later versions of the calculator, the presentation of the deflection angle (Germ. Vorhaltwinkel) was abandoned. The impact angle (Germ. Schneidungswinkel) was presented instead.

The knob (10) and dial (14) of the angle on the bow and dial (32) showing the deflection angle

Photo 7. The knob (10) and dial (14) of the angle on the bow and dial (32) showing the deflection angle

The torpedo triangle looks as on the drawing below:

Torpedo triangle

Drawing 5. Torpedo triangle

The law of sines applied to this triangle looks as follows:

vtsinγ=vgsinβ
that is

sinβ=sinγ∗vgvt
Because the component receives the quotient of the target and torpedo speed, the following substitution can be made:

u=vgvt
which results in:

sinβ=u∗sinγ
 

Because in the triangle the sum of all angles is always equal to 180°, it can be noted:

γ=180°−(α+β)
That is (due to the periodical feature of the sines function)

sinγ=sin(α+β)
So we get:

sinβ=u∗sin(α+β)
which can be transformed to the final result:

ctgβ=1u∗sinα–ctgα
That means, that deflection angle β is calculated after entering the quotient of the target and torpedo speed and torpedo impact angle:

β=arcctg(1u∗sinα–ctgα)
The component for solving the torpedo triangle is (most likely) implemented as a set of 3‑dimensional cams and differential gears:

2-dimensional cam, implementing the function ctg α
3-dimensional cam implementing the function u * sin α
2-dimensional cam inverting the function u * sin α
differential gear performing the subtraction
2-dimensional cam implementing function arc ctg
 

 Presumed implementation of the component for solving the torpedo triangle

Drawing 6. Presumed implementation of the component for solving the torpedo triangle