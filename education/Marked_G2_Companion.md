# A family of torsion-free $G_2$ metrics

A reading companion to Patrick Iben’s paper on quantitative continuation of torsion-free $G_2$ structures on a Joyce resolution.

## How to read

The letter P followed by digits in each entry heading means Passage and its reading number. Locate it by section and manuscript lines. Read the worked question before the answer. Follow the linked idea for a second use of the argument.

## What the result leaves open

The period distinguishes classes in the fixed marking. Changing the marking is a different question.

Uniqueness requires the same trial and gauge, an invariant primitive, and the stated point neighborhood.

The interval need not be maximal. Local extension does not give the same numerical bounds farther away.

The arithmetic proof uses supplied constants. The geometry and the physical estimates require separate arguments.

The two operating systems used the same hardware. Their agreement alone cannot establish the mathematical estimates.

## The period fixes the scale

### P01. One space for many scales

**Where we are** Abstract, manuscript lines 46-48. Lesson 1 in the study guide develops the same argument.

See also Passage 4. Holonomy is the group of changes to a frame made by transport around loops. A torsion-free form stays unchanged under transport for its own metric. The symbol $G_2$ names a group of rotations preserving the special three-form in seven dimensions. The theorem asserts a smooth family for every real scale in the closed interval and gives a local uniqueness statement for the chosen equation.

**What the passage is doing** The paper specifies the range, the field to be changed, and how closely it must follow a field we can write down. Suppose you know the answer at both ends. Which estimates would you still need before you could choose a size between them?

**In ordinary language** A marking gives names to the same points, spheres, and circles as the shape changes. A three-form assigns a signed number to three directions at each point. Its integral on a closed three-dimensional piece is a period.

Take the third marked circle in its positive direction. Carry it with the sphere as the scale grows. Use the direction fixed for the sphere in the paper. You can ask for a chosen total before you know how to solve the equation for the shape. In this paper the total selects the size to use. Finding a good shape at either end of a range would leave a question about all the sizes between. Each short interval comes with bounds that hold throughout it. At each join the shapes built from the left and right must agree.

A compass gives a simple way to think about transport. Carry it along the surface while following a rule for keeping its direction. A trip back to the start need not restore its original direction. The special field in this paper must be preserved by every such trip under the final rule.

**Evidence status** Analytic. The period calculation, solution estimate, and length comparison enter separately. The interval statement uses the computer-assisted bounds under the stated execution assumptions.

**Do not accidentally conclude** Counting the tested sizes misses the claim about every real scale. Identifying points across scales does not show that their distances stay fixed.

**Try it** Compare the periods at the two ends using the square law $p=\pi a^2$.

Answer: The scale increases by a factor of three. Its square grows by nine, so the period grows by nine as well.

### P02. Choose the period first

**Where we are** Section 1, manuscript lines 62-72. Lesson 1 in the study guide develops the same argument.

See also Passage 16. A positive form here has the same algebraic shape as the standard form after an invertible change of frame. This property makes a metric available. A path of such forms can be studied through the changing lengths of vectors. The argument converts a small point bound into a two-sided metric comparison. It also prices the third derivative on a larger ball of forms.

**What the passage is doing** Earlier existence results motivate a sharper question about a specified range. A previous answer at one size can use a different starting field. Start with a period and no metric. Which quantity can you recover immediately, and which still needs a solution of an equation?

**In ordinary language** A background is the explicit starting field at the chosen size. A metric tells you how to measure lengths and angles. Each allowed starting or corrected form in the paper determines its own metric, so changing the field can change distances.

Suppose you need a distance on the final space. You can work on the starting space if you know the worst possible change of length. Take any path between your points. Its length is a sum in the limit of many short lengths. A common upper factor for every short length works for the path too. Now take the least length over the paths. Reverse the roles and repeat. Even if the shortest paths differ, the same factor works both ways. This explains the value of a bound over the whole space.

A period is especially helpful because the second change of the field cannot alter it. Think of solving a hard problem with a label already attached to the answer. The label survives the solve. It tells you which starting field to consult when you come back to the distance problem. Patrick Iben used the signed charts in two earlier papers. The first scale lies inside this interval. The other sits at its left end. The new transition extends farther, so its estimates need their own proof.

**Evidence status** Scope. This describes what follows from the stated evidence and where its use stops.

**Do not accidentally conclude** A result for sufficiently small sizes may give no usable endpoint. Two forms with equal periods need not agree at each point.

**Try it** Which positive size gives $p=\pi/40000$? What happens if you double that size?

Answer: Cancel $\pi$, then take the positive square root. This gives $1/200$. Doubling it gives $1/100$ and quadruples the period.

### P03. Measure both size and change

**Where we are** Section 1, manuscript lines 74-84. Lesson 1 in the study guide develops the same argument.

See also Passage 36. A torsion bound here limits the failure of the background to be parallel. It gives a bound on the rate of change in each unit direction. To bound the change over a short path, multiply that rate by a length. The list of squared torsion bounds yields an allowance for changes in the starting field along a short path. This allowance enters the second table and the nonlinear estimate.

**What the passage is doing** The norm adds the worst point value and the worst weighted difference along every allowed minimizing path in the background metric. Imagine that an arrow makes no turn when you carry it along the path. Could its coordinate entries change along the way?

**In ordinary language** Parallel transport moves a value along a path without turning it in a moving frame that follows the metric. A chord here means a shortest path of positive length within the chosen cutoff. A seminorm can vanish on a nonzero field.

Place identical arrows at the ends of a curved path. Their coordinate lists might differ simply because the coordinate axes turn. Bring the far arrow back along the path before you subtract. The same rule applies to the field of interest. A short path gives the field less room to change. The square root weight grows as the path shrinks. A smooth field with a bounded rate of change still passes this test. Its difference shrinks at least as fast as the length. A separate test measures the largest size anywhere.

There is a useful test for what the weight does. Halve the path twice. If the difference halves once, the weighted value stays the same. If the difference stays fixed instead, its weighted value doubles. This is why the short paths cannot be dropped just because their lengths are small.

**Evidence status** Definition. The convention fixes the meaning of the expressions that follow.

**Do not accidentally conclude** Testing just one path between tied endpoints can miss a larger change. Taking the larger of the two tests can understate their sum.

**Try it** Use $s=a/40$. Compare the weight at full length with the weight at $\ell=s/4$.

Answer: At full length it is one. On the shorter path it is $\sqrt{4}=2$. A rate limit $D$ gives a weighted difference at most $Ds/2$ there.

### P04. What a corrected field must do

**Where we are** Theorem 1.1, manuscript lines 86-99. Lesson 1 in the study guide develops the same argument.

See also Passage 44. Gauge removal shows that the extra term used to solve a restricted equation actually vanishes. A coclosed form has zero adjoint derivative. For the final positive form this test uses the metric made by that form itself. The argument uses closedness, the point tube, and the two eigenvalues on two-forms. Full holonomy also uses simple connectivity and the compact holonomy criterion.

**What the passage is doing** The theorem asserts a smooth family for every real scale in the closed interval and gives a local uniqueness statement for the chosen equation. Follow a closed loop twice. Which objects must return unchanged if the final three-form is parallel, and which may still turn?

**In ordinary language** Holonomy is the group of changes to a frame made by transport around loops. A torsion-free form stays unchanged under transport for its own metric. The symbol $G_2$ names a group of rotations preserving the special three-form in seven dimensions.

A field can give a good estimate of a shape without solving the final equation. Begin with the written field. Add a first change chosen by hand. Solve for a second change that removes the error left by the first. Both changes have zero integral on closed cycles. Their sum must meet the size and change test. The new field now supplies its own rule of transport. Showing that this rule preserves the field places a limit on possible rotations. Showing that the whole permitted group occurs takes a further argument.

The word smooth also refers to changing the scale. Fix a point using the marking and vary the size slightly. The value of the field there should change smoothly. Having a smooth answer on the space at each single size would still leave this second kind of smoothness to prove.

**Evidence status** Analytic. The period calculation, solution estimate, and length comparison enter separately. The interval statement uses the computer-assisted bounds under the stated execution assumptions.

**Do not accidentally conclude** A small change alone gives no exact solution. Uniqueness requires the specified trial, invariant primitive, and gauge within the stated point bound.

**Try it** Does the quoted displacement ceiling fit the point tube?

Answer: Yes. $0.000353560282348876<0.0005=1/2000$. The point norm cannot exceed the sum of the point norm and the nonnegative chord seminorm.

### P05. A straight line of classes

**Where we are** Corollary 1.2, manuscript lines 101-114. Lesson 1 in the study guide develops the same argument.

See also Passage 9. A collar is a region joining two different formulas. A cutoff is a smooth weight that goes from zero to one. When every positive order derivative vanishes at an end, the weight joins smoothly to a constant there. The sphere integral fixes the period, and matching the inner and outer potentials gives a closed background with disjoint collars.

**What the passage is doing** The positive square root recovers the scale smoothly from a marked period. The converse direction uses the calculated integral over the sphere and circle. Imagine moving the same marked cycle to a nearby representative in its class. What does the lack of a boundary buy you here?

**In ordinary language** An exact form is the exterior derivative of another form, called its primitive. The exterior derivative measures signed change on small boundaries. Stokes' theorem says its integral over a piece equals the integral of the primitive on that piece's boundary.

Think of the faces that separate adjacent pieces of a closed surface. Each shared face receives opposite signs from the two pieces. Add all the boundary totals and the shared terms cancel. Nothing remains at the outside because this surface has no edge. The same rule works in higher dimensions. This is why adding an exact change keeps our period. The period grows strictly with the positive size. In the marked space, equal classes would give equal totals on every closed cycle. One different total already rules out equality.

Each filling has three sphere and circle products. Only the period for the third circle varies. The positive direction fixes its sign. The fixed exterior and these local data determine the class on the whole space. Hence the class traces a line as the square of the scale varies. A metric depends on the form in a different way. On a tangent plane the area can pick up a length factor twice. This gives the two bounds in the corollary.

**Evidence status** Analytic. The period calculation, solution estimate, and length comparison enter separately. The interval statement uses the computer-assisted bounds under the stated execution assumptions.

**Do not accidentally conclude** The integral fixes the class along this marked path. It gives no exact area in the corrected metric. Roundness and minimality are separate questions.

**Try it** Where is $a=1/200$ on the line of classes? Measure the fraction from the left end.

Answer: In units of the smallest period the endpoints are $1$ and $9$. Here the period is $9/4$ in those units. The fraction is $(9/4-1)/(9-1)=5/32$.

## How to replace a singular torus

### P06. Count the pieces before filling

**Where we are** Section 2, manuscript lines 116-131. Lesson 2 in the study guide develops the same argument.

See also Passage 10. Cohomology groups closed forms together when their difference is exact. Closed means the exterior derivative vanishes. A harmonic form has both its exterior derivative and the corresponding adjoint derivative equal to zero. The proof establishes simple connectivity and eliminates invariant harmonic two-forms. It also counts the full space of real three-dimensional period coordinates.

**What the passage is doing** The signs preserve the flat three-form. The normal directions to each singular torus are identified with their simultaneous negatives. Label an upstairs torus and its images before you count downstairs. At what point in the count do those labels cease to be distinct?

**In ordinary language** A torus is a box whose opposite faces are joined. A quotient identifies points related by a listed symmetry. A point fixed by a symmetry stays in place under that operation, even when nearby points move.

Fold a circle by reflecting it. Most points have partners. Points without distinct partners behave differently because the two partners coincide there. In the paper the fixed sets are whole small tori. A shift along a direction left unchanged by a reflection prevents any point from staying still. Applying this test leaves three families. For each family, every reversed coordinate has two choices and each free coordinate runs around a circle. The remaining symmetries collect these tori into groups. Counting one representative per group gives the number of places that need smooth replacements.

Why replace a whole family of points at once? Close to one of the fixed tori, the three directions along it remain ordinary circle directions. The difficulty lies in the four directions across it. The replacement keeps those three circles and changes the same kind of normal piece along them.

**Evidence status** Definition. The convention fixes the meaning of the expressions that follow.

**Do not accidentally conclude** Counting all lifted axes counts the same site several times. Ignoring a translation can give a fixed set to a map that has none.

**Try it** In a unit circle solve $x=-x+1/2$ modulo one, then count the fixed tori for four reversed coordinates.

Answer: The two answers are $1/4$ and $3/4$. Four choices of coordinate, each with two options, give $2^4=16$ tori per family.

### P07. Read the signs in a local frame

**Where we are** Section 2, manuscript lines 133-150. Lesson 2 in the study guide develops the same argument.

See also Passage 19. A Gram matrix lists the dot products of a collection of vectors. Diagonal entries give squared lengths. Off-diagonal entries record how far two vectors point together or against one another when expressed in the same frame. A signed comparison controls the leading map. Separate bounds pay for changes of frame, mixed terms, and the final conversion to the background.

**What the passage is doing** The coordinate maps identify the standard flat form with one product formula. The orientation comes from the positive form itself. Try reversing the order of two legs of the coordinate frame. Which sign would change even if all lengths stayed exactly the same?

**In ordinary language** Orientation is a choice of which ordered frames count as positive. A chart is a local coordinate system. A blade is a basic alternating product of coordinate directions or their duals. Swapping any two of its slots changes its sign.

A signed chart can change the order of the axes and reverse some of them. Keep a separate tally of both effects. A change in order can cancel a sign from a reversed axis. The chart formulas put each family into the same local form. This lets the argument use the same radial functions on three different families. The signs return when several contributions are written in one common frame. Adding their sizes first would lose any offset between them. Choosing the wrong sign can even turn a difference into a sum.

A handy check is to follow one ordered triple all the way to its new coordinates. Write a minus sign every time you exchange neighbors. Add the signs from the coordinate changes themselves. If you put things in order before recording the signs, the source of a wrong sign can be hard to locate.

**Evidence status** Definition. The convention fixes the meaning of the expressions that follow.

**Do not accidentally conclude** A positive radial factor cannot determine the sign of a blade. The order in a printed coordinate list need not be the positive orientation.

**Try it** The first chart sets $(x_1,x_2,x_3)=(-y_3,-y_2,y_1)$. Pull back $\mathrm d x^{123}$. Count signs before putting the factors in increasing order.

Answer: The two minus signs cancel. Reversing the order of the three tangent factors gives the remaining minus sign, so the term becomes $-\mathrm d y^{123}$.

### P08. Follow the sphere through the change of size

**Where we are** Section 2, manuscript lines 152-168. Lesson 2 in the study guide develops the same argument.

See also Passage 9. A collar is a region joining two different formulas. A cutoff is a smooth weight that goes from zero to one. When every positive order derivative vanishes at an end, the weight joins smoothly to a constant there. The sphere integral fixes the period, and matching the inner and outer potentials gives a closed background with disjoint collars.

**What the passage is doing** The radial marking gives a smooth identification at both poles of the exceptional sphere and leaves the exterior fixed. Place a pin on the central sphere. Which of the two radii in the formula stays attached to that pin as the scale varies?

**In ordinary language** The bolt is the sphere put in place of the tip of the normal cone. The core is the region close to that sphere. An angular circle shrinks to a point there while the sphere itself retains positive size.

Use a reference radius to label points and a physical radius to measure where the current formula applies. Right next to the sphere, the fourth power of each radius minus the fourth power of its own starting size stays the same. Far away the radii agree. Between these regions a smooth weight joins the two rules. The derivative estimate makes sure the order of the radii never reverses. At the sphere a raw radial coordinate can mislead. Two smooth local coordinate systems instead cover the whole sphere and show that the identification extends there.

Picture the ordinary angle around the center of a disk. The angle has no single value at the center, yet the disk can be perfectly smooth there. In the same spirit a bad looking radial expression at the sphere calls for a test in coordinates that stay smooth at the sphere.

**Evidence status** Analytic. The local product formulas fix the sign and scale. The topology uses the full collection of fillings and the action of the remaining shifts.

**Do not accidentally conclude** A singular expression for a radial frame does not prove a singular metric. Checking a positive derivative away from the sphere leaves the sphere itself to check.

**Try it** In the inner rule put $r=a_0$ in $R^4=r^4+a^4-a_0^4$. Which physical radius results?

Answer: The reference powers cancel and $R^4=a^4$. Both radii are positive, so $R=a$. The same marked sphere follows the changing physical radius.

### P09. Match the period and the two edges

**Where we are** Section 2, manuscript lines 170-196. Lesson 2 in the study guide develops the same argument.

See also Passage 18. Compact support here means a change vanishes beyond a bounded region. Smoothing by convolution averages nearby copies with a chosen weight. An even weight treats offsets to the left and right equally. The compact radial trial has the same exceptional periods as the background. Together with exactness outside, the topological test makes its difference exact.

**What the passage is doing** The sphere integral fixes the period, and matching the inner and outer potentials gives a closed background with disjoint collars. Reverse just the direction around the circle. How would the reading change even if both the sphere and the clock on the circle stayed the same?

**In ordinary language** A collar is a region joining two different formulas. A cutoff is a smooth weight that goes from zero to one. When every positive order derivative vanishes at an end, the weight joins smoothly to a constant there.

Start on the sphere. Only one of the three normal pieces contributes there. Pair it with the positive third tangent circle and keep the two minus signs. The circle makes one complete turn in the marked coordinate. Now move out through the collar. The outside formula contains a term that grows near the axis. Subtract that part before using the remaining smooth term in the collar. At the outer edge the radial formula puts the removed part back. This way the two descriptions give the same field and all its derivatives at the join.

The inside and outside formulas have different jobs. The inner one provides the right smooth sphere. The outer one respects the repeated pattern of the torus. The region between them has positive width, so there is space to make a gradual change while retaining both exact rules near their own edges.

**Evidence status** Analytic. The local product formulas fix the sign and scale. The topology uses the full collection of fillings and the action of the remaining shifts.

**Do not accidentally conclude** Half-period symmetry of the field does not halve the chosen cycle. Equality of values alone would leave derivatives at the join unchecked.

**Try it** Multiply the four period factors $-1$, $-a^2/4$, $4\pi$ and $1$. Compare twice the outer radius $23/200$ with the axis separation $1/4$.

Answer: The period is $(-1)(-a^2/4)(4\pi)(1)=\pi a^2$. Also $2(23/200)=0.23<1/4$, leaving room between neighboring collars.

### P10. Which directions survive the symmetries?

**Where we are** Section 2, manuscript lines 198-203. Lesson 2 in the study guide develops the same argument.

See also Passage 11. A gauge is a rule that removes freedom in how we describe a solution. Here it restricts a two-form used to produce the last change. Type $14$ means the part perpendicular to the directions obtained by inserting a vector into the starting form. The gauge acts on the primitive of the last correction. The first prescribed change can move as the scale varies.

**What the passage is doing** The proof establishes simple connectivity and eliminates invariant harmonic two-forms. It also counts the full space of real three-dimensional period coordinates. Compare a free period in cohomology with a coefficient allowed by a symmetry. What happens to the latter if a symmetry reverses its sign?

**In ordinary language** Cohomology groups closed forms together when their difference is exact. Closed means the exterior derivative vanishes. A harmonic form has both its exterior derivative and the corresponding adjoint derivative equal to zero.

A loop around a missing piece can keep a space from being simply connected. In the filled space that loop can shrink away. Here the loops that vanish also remove the translations that generated the old group. There is a second count to do with forms. Each sphere gives a possible two-dimensional measurement. One of the remaining symmetries reverses its sign. An unchanged field must therefore give zero on it. For three-dimensional measurements before this symmetry test, each sphere can be paired with any of three tangent circles. The flat region supplies further directions.

To see the effect of a sign, imagine assigning a single real number to the sphere. You can add, subtract, and scale these measurements. A reflection that sends the measurement to its negative rules it out if the assignment must remain unchanged. The larger count asks a question without that extra rule.

**Evidence status** Analytic. The local product formulas fix the sign and scale. The topology uses the full collection of fillings and the action of the remaining shifts.

**Do not accidentally conclude** Vanishing in the invariant part leaves room for other two-forms. The full period count precedes the restriction to symmetric fields.

**Try it** Combine seven bulk coordinates with the three choices at each of twelve sites. What does a sign reversal force on an invariant number $x$?

Answer: The count is $7+12\cdot3=43$. If $x=-x$ over the real numbers, then $2x=0$ forces $x=0$.

## An equation with positive energy

### P11. Choose a primitive for the correction

**Where we are** Section 3, manuscript lines 205-210. Lesson 3 in the study guide develops the same argument.

See also Passage 17. A fixed point is an input that the rule sends back to itself. A trial is the first explicit change. Its defect is the error left in the equation. A linear response scales in direct proportion to its source. The two weak solves use different tests. The sign in the second definition combines with the subtraction in the update.

**What the passage is doing** The gauge acts on the primitive of the last correction. The first prescribed change can move as the scale varies. If two choices of primitive have the same derivative, which quantity in the geometric equation can distinguish between the two choices?

**In ordinary language** A gauge is a rule that removes freedom in how we describe a solution. Here it restricts a two-form used to produce the last change. Type $14$ means the part perpendicular to the directions obtained by inserting a vector into the starting form.

Two different functions can have the same derivative. To find a single function from that derivative you need another rule. The problem here has more freedom, but the same concern arises. The paper picks the allowed directions at each point using the starting field. It also limits the search to fields unchanged by the designated shifts. The equation is weak in the sense that it can be tested by integration against other fields. These tests let the proof control the size of the solution before showing that it has all the derivatives it needs.

The extra rule is local in a precise way. At each point the starting form picks a special collection of directions. The primitive must avoid those directions at that very point. Asking only that an average over the whole space vanish would allow errors at different points to cancel one another.

**Evidence status** Definition. The convention fixes the meaning of the expressions that follow.

**Do not accidentally conclude** Imposing the rule on the whole trial changes the problem. Solving a projected equation still leaves a final check on the missing directions.

**Try it** Count the dimensions of the two-form space in seven dimensions, then remove seven independent directions.

Answer: There are $7\cdot6/2=21$ pairs. Removing the seven vector directions leaves fourteen. This count alone does not prove the estimates on that space.

### P12. Turn the linear equation into energy

**Where we are** Section 3, manuscript lines 212-227. Lesson 3 in the study guide develops the same argument.

See also Passage 13. A spectral gap here is a positive lower bound on energy divided by squared size for every nonzero allowed field. A frequency counts oscillations around a circle. Angular modes separate the different ways a field can vary around a sphere. The core analysis treats tangent oscillations, constant modes, and the radial boundary terms. The gap for the physical metric also needs the exterior comparison.

**What the passage is doing** The fiber identity acts at a single point. Its consequences for allowed test fields give the symmetric integrated form used for both inverses. Focus on the direction that had a negative coefficient. What contribution from the gauge makes the combined square useful as an energy?

**In ordinary language** Coercivity means energy is large enough to control the size of a field. An adjoint moves an operation between the two sides of an integrated pairing. The pairing takes an inner product at each point and adds it over the space.

Think of the energy as a bill made of two squares and one deduction. The first two measure changes of a field. The deduction comes from a defect in the starting shape. If the positive terms always dominate the deduction by enough, a field with zero energy has to vanish. To see which squares occur, apply the special algebra of the starting form to a test in the allowed directions. Its two derivative expressions are related. The coefficients in the linear equation and the extra gauge term then give the required positive sum.

One way to read the lower bound is to fix the size of a test field first. If that size is one, there is a common positive floor for its energy. Rescaling the field then gives the rule for every size, because both the energy and the squared size change by the same factor.

**Evidence status** Analytic. The calculation combines identities at a single point with estimates on the compact space. The latter depend on the indicated bounds in the supplement.

**Do not accidentally conclude** Leaving out the negative term overstates the lower bound. A formula valid for the allowed bundle need not hold for an arbitrary two-form.

**Try it** In the linear term one square has coefficient $-1/2$. Add the gauge coefficient $3/2$. What coefficient remains?

Answer: The sum is one. Reversing the sign of the gauge contribution would give negative two and destroy this energy argument.

### P13. Keep the least energy positive

**Where we are** Section 3, manuscript lines 229-249. Lesson 3 in the study guide develops the same argument.

See also Passage 14. Distortion bounds the factor by which lengths can change in either direction. A density gives the amount contributed per unit coordinate volume. A squared form density includes both the size of the form and the volume used to integrate it. The reflected exterior estimate and the core estimate transfer through neighboring derivative operators. The remaining lower bound supplies the inverse on the compact space.

**What the passage is doing** The core analysis treats tangent oscillations, constant modes, and the radial boundary terms. The gap for the physical metric also needs the exterior comparison. Try a wave that stays constant around the circle. Which part of the lower bound must now come from the geometry across the circle?

**In ordinary language** A spectral gap here is a positive lower bound on energy divided by squared size for every nonzero allowed field. A frequency counts oscillations around a circle. Angular modes separate the different ways a field can vary around a sphere.

Send a wave around a circle. If shifting by half the circle leaves it unchanged, it must repeat twice or more unless constant. This gives a strong lower bound for waves that do vary. The constant part needs a different test. Changes of sign rule out some low energy choices. For the ones left over, small matrices measure the angular energy. The proof checks the low cases one by one and gives a common bound for all higher cases. Radial estimates must also allow the field to have any value at the outside of the core.

A finite check can reach infinitely many waves if a proof first shows that all waves beyond the list cost enough energy. Below that cutoff each entry needs its own reason. The first omitted cases deserve care because a general estimate that grows with frequency is often weakest at the start.

**Evidence status** Analytic. The calculation combines identities at a single point with estimates on the compact space. The latter depend on the indicated bounds in the supplement.

**Do not accidentally conclude** A bound on nonconstant modes leaves the constant mode open. Setting the outer value to zero could rule out actual solutions.

**Try it** For a nonzero wave of shortest frequency on a half-unit circle, square the angular wave number.

Answer: The wave number is $2\pi/(1/2)=4\pi$. Its square is $16\pi^2$. A constant wave gives zero in this test, which explains the separate argument.

### P14. Transfer the estimate to the real metric

**Where we are** Section 3, manuscript lines 251-260. Lesson 3 in the study guide develops the same argument.

See also Passage 16. A positive form here has the same algebraic shape as the standard form after an invertible change of frame. This property makes a metric available. A path of such forms can be studied through the changing lengths of vectors. The argument converts a small point bound into a two-sided metric comparison. It also prices the third derivative on a larger ball of forms.

**What the passage is doing** The reflected exterior estimate and the core estimate transfer through neighboring derivative operators. The remaining lower bound supplies the inverse on the compact space. When a ratio gives the lower bound, choose the unfavorable change for its numerator first. What change of denominator makes the ratio smaller still?

**In ordinary language** Distortion bounds the factor by which lengths can change in either direction. A density gives the amount contributed per unit coordinate volume. A squared form density includes both the size of the form and the volume used to integrate it.

When one axis grows, the local volume grows with it. A coefficient measured against that direction can shrink, since the same total is now spread over a longer edge. Squaring the coefficient and multiplying by volume leaves a single factor, up or down. Count all seven axes this way. The energy comparison is a ratio. Its top can shrink at the same time that its bottom grows. There is a price on each side. After this change of metric the proof still has to allow for the small negative term in the energy.

It helps to look at an extreme shape. Stretch one axis and leave every other axis alone. Components that use the stretched direction can shrink in the new norm. Components that miss it still gain from the larger volume. One safe estimate must handle both effects, even for a mixture of components.

**Evidence status** Analytic. The calculation combines identities at a single point with estimates on the compact space. The latter depend on the indicated bounds in the supplement.

**Do not accidentally conclude** A bound for the comparison metric alone can be too optimistic. Taking only the top of the ratio misses the possible change in the denominator.

**Try it** If each integrated square changes by at most a factor $k^7$ both ways, what lower factor remains for their ratio?

Answer: Let the numerator fall by $k^7$ and the denominator grow by $k^7$. The ratio retains at least $k^{-14}$ of its old value.

### P15. Control the curved part of the equation

**Where we are** Section 3, manuscript lines 262-266. Lesson 3 in the study guide develops the same argument.

See also Passage 37. A Taylor remainder measures what a linear approximation misses. A multiplier here bounds how much that remainder changes for a small change in its input. Torsion measures a failure of the starting geometry to preserve its form under transport. The paper prices the point and transported differences separately, then integrates a common quadratic multiplier from the trial bound to the end of the correction.

**What the passage is doing** A finite polynomial identity gives the second derivative bound. Changing the frame and differentiating the identity for that change controls the third derivative. Write out the square of a sum by hand. How many times does the same mixed product appear in the full array of terms?

**In ordinary language** The Hessian is the second derivative, which measures how the first derivative changes. Here it takes two input forms and gives a new form. A fiber means the vector space of all possible values at one point.

Write down each pair of input coordinates, allowing repeated coordinates. Products of those pairs give terms of degree four. A claim about the square of the second derivative now becomes a claim about a matrix. The calculation checks every coefficient of the polynomial and shows the matrix has positive energy. This gives a bound when the two inputs agree. To handle different inputs, look at the answer along one chosen output direction. The resulting symmetric matrix has its largest absolute eigenvalue controlled by the equal input test. Then allow all output directions.

Why start with the same vector twice? A single repeated input produces a polynomial in just one list of coordinates. The resulting check is shorter. To recover mixed inputs without wasting the constant, measure the output along one unit direction at a time. This converts the problem to a real symmetric matrix.

**Evidence status** Analytic. The calculation combines identities at a single point with estimates on the compact space. The latter depend on the indicated bounds in the supplement.

**Do not accidentally conclude** Checking isolated vectors cannot certify every direction. Counting ordered pairs would give a different matrix and incorrect weights for off-diagonal terms.

**Try it** How many products are needed for $35$ coordinates if order within a pair does not matter?

Answer: There are $35$ squares and $35\cdot34/2$ distinct mixed terms. This gives $630$ products. A mixed term occurs twice in a full double sum.

### P16. Translate a field error into a distance bound

**Where we are** Section 3, manuscript lines 268-284. Lesson 3 in the study guide develops the same argument.

See also Passage 47. Scope means the precise range of objects and conclusions covered by an argument. A uniform estimate has one ceiling for all members of that range. The least possible ceiling could still be smaller. The conclusion combines the period coordinate and metric comparison. The available software and earlier single-size calculations have different roles in that conclusion. The paper also describes automated assistance with writing, derivations, and review. Those roles do not replace mathematical evidence.

**What the passage is doing** The argument converts a small point bound into a two-sided metric comparison. It also prices the third derivative on a larger ball of forms. Compare one path in two metrics. What operation on all the path lengths turns a bound for that path into a bound for distance?

**In ordinary language** A positive form here has the same algebraic shape as the standard form after an invertible change of frame. This property makes a metric available. A path of such forms can be studied through the changing lengths of vectors.

Join the old field to the new one by a straight line in each space of values. Watch the greatest factor by which a vector might stretch or shrink along this line. A bound on how fast the inverse cube of that factor can decrease stops the factor from growing too large. It also keeps the changes of frame from collapsing. This explains why the line stays inside the allowed class of forms. The same estimate works for all directions at every point. One may now compare lengths of paths and distances.

Following the whole segment matters. A formula valid only for allowed forms could stop working on the way to the final field. Here the estimate keeps both a frame and its inverse bounded. A limit of such changes of frame still has an inverse, which prevents that kind of exit.

**Evidence status** Analytic. The calculation combines identities at a single point with estimates on the compact space. The latter depend on the indicated bounds in the supplement.

**Do not accidentally conclude** A length factor and a squared length factor differ. A bound for a displacement of forms does not directly measure the displacement of points.

**Try it** Put the upper threshold $1/2000$ into the length formula $(1-2t)^{-1/3}$.

Answer: Here $1-2t=999/1000$. The length factor is $(1000/999)^{1/3}$. Its reciprocal gives the lower comparison, so the statement works in either direction.

## The first response and the radial trial

### P17. Separate the first response from the remainder

**Where we are** Section 3, manuscript lines 286-306. Lesson 4 in the study guide develops the same argument.

See also Passage 40. The closure of a set contains every limit reached by a convergent sequence from it. A complete space contains the limits of all sequences whose terms eventually get arbitrarily close to one another. A fixed point of an update stays put. The argument uses the closure of the smooth admissible inputs. It does not require an approximation theorem for every field with finite physical norm.

**What the passage is doing** The two weak solves use different tests. The sign in the second definition combines with the subtraction in the update. Test the update with no correction. Where exactly do the two nonlinear terms agree, and which source remains to move the solution?

**In ordinary language** A fixed point is an input that the rule sends back to itself. A trial is the first explicit change. Its defect is the error left in the equation. A linear response scales in direct proportion to its source.

At a given size, fix the trial first. Solve a linear equation for the response to its defect. That answer stays the same through the later steps. The next term does change with each step. It measures the part of the true equation missed by its linear approximation. Subtract the value of that remainder at the trial so you only pay for the new change. Then pass the result through a second linear solve. A solution that repeats exactly after this update solves the projected equation with the chosen primitive.

Think through two runs at the same size with different guesses. The prescribed term is identical in both updates. On subtracting, it drops out. What remains depends on the gap between the guesses. This is the quantity that must shrink if the process is to give a unique answer.

**Evidence status** Analytic. The weak equation sets the sign. The compact trial estimates also use the stated profile, the common frame, and the actual support of each term.

**Do not accidentally conclude** The constant response cannot be charged again in a difference of two updates. Reversing a sign may preserve a norm bound while changing the equation.

**Try it** What is the first update if the correction starts at zero?

Answer: The two remainder values at the trial agree and subtract to zero. The second linear solve then gives zero, and the first update is exactly $Y$.

### P18. Build a trial that ends at a finite radius

**Where we are** Section 4, manuscript lines 308-314. Lesson 4 in the study guide develops the same argument.

See also Passage 19. A Gram matrix lists the dot products of a collection of vectors. Diagonal entries give squared lengths. Off-diagonal entries record how far two vectors point together or against one another when expressed in the same frame. A signed comparison controls the leading map. Separate bounds pay for changes of frame, mixed terms, and the final conversion to the background.

**What the passage is doing** The compact radial trial has the same exceptional periods as the background. Together with exactness outside, the topological test makes its difference exact. Draw the support of the modification around two nearby cores. Which distances protect the core, and where can the supports still overlap?

**In ordinary language** Compact support here means a change vanishes beyond a bounded region. Smoothing by convolution averages nearby copies with a chosen weight. An even weight treats offsets to the left and right equally.

Draw a tent with straight sides. Its corners would make derivatives difficult to use. Shift the tent by small amounts and take a smooth weighted average. Integrate the result from the current radius outward and divide by the total. Before the tent starts the fraction is one. Past its last point it is zero. This gives a smooth way to pass from the required central formula to the flat one. Where tubes meet away from their centers the changes add. Close to any one sphere the other changes have already stopped.

The weight in the radial integral is important. A thin shell far out contains more room than a shell of the same width near the center. Averaging the tent alone would lead to a different normalization. The paper uses the weighted integral both in the top and in the bottom of the fraction.

**Evidence status** Analytic. The weak equation sets the sign. The compact trial estimates also use the stated profile, the common frame, and the actual support of each term.

**Do not accidentally conclude** Compact support alone does not force zero periods. Disjoint central regions still allow overlaps farther from the spheres.

**Try it** Test the separation of the inner and outer radii against $1/4$.

Answer: The sum is $1/100+29/125=0.242<0.25$. The remaining distance is $0.008$, enough to keep another tube's change away from the inner region.

### P19. Add the signed contributions before measuring

**Where we are** Section 4, manuscript lines 316-316. Lesson 4 in the study guide develops the same argument.

See also Passage 7. Orientation is a choice of which ordered frames count as positive. A chart is a local coordinate system. A blade is a basic alternating product of coordinate directions or their duals. Swapping any two of its slots changes its sign. The coordinate maps identify the standard flat form with one product formula. The orientation comes from the positive form itself.

**What the passage is doing** A signed comparison controls the leading map. Separate bounds pay for changes of frame, mixed terms, and the final conversion to the background. Try two equal columns with opposite input weights. At which step would replacing both contributions by their magnitudes destroy the cancellation?

**In ordinary language** A Gram matrix lists the dot products of a collection of vectors. Diagonal entries give squared lengths. Off-diagonal entries record how far two vectors point together or against one another when expressed in the same frame.

Two equal arrows pointing opposite ways give zero when added. If you add only their lengths you get twice the length of either. The distinction matters where several tubes contribute to the same field. Move all terms into the same ordered axes, keep their signs, then form the matrix that measures the sum. This works for the leading part of the error. The remaining changes include products from different tubes. They have to be counted too. A derivative can land on either member of such a pair, so order matters in this last sum.

Checking directions one at a time can miss how they interact. In a matrix two individually small columns might add together for one input and cancel for another. The largest possible size after adding depends on the cross terms. Those terms are exactly what the off-diagonal entries keep for the calculation.

**Evidence status** Analytic. The weak equation sets the sign. The compact trial estimates also use the stated profile, the common frame, and the actual support of each term.

**Do not accidentally conclude** Orthogonality of some columns does not imply all columns are orthogonal. Counting unordered pairs can omit a derivative on the other factor.

**Try it** Apply the block $\tfrac19\begin{pmatrix}6&6&-3\\6&6&-3\\-3&-3&6\end{pmatrix}$ to the column $(1,-1,0)^{\mathsf T}$.

Answer: Its first two columns agree, so the product vanishes. This is a real cancellation in the leading block. It gives no cancellation estimate for the separate nonlinear errors.

## A smooth change of trial

### P20. Carry selected waves through the core

**Where we are** Section 4, manuscript lines 318-324. Lesson 5 in the study guide develops the same argument.

See also Passage 22. A strict margin is the positive difference between a limit and a guaranteed ceiling below it. A continuous quantity with a strict margin stays below the limit on some neighborhood. The argument need not give the width of that neighborhood. The first change can use any sufficiently small width from the stated sequence. The second switch stays within one chart and uses the larger endpoint allowances.

**What the passage is doing** The signed prescription splices regular curved lifts to flat data and controls the omitted terms. Taking the exterior derivative then produces the trial. Compare matching a scalar value with matching a derivative in every direction. Which term keeps the splice valid if only the first match is known?

**In ordinary language** A Fourier mode is a wave with a fixed rate of repetition around a circle or torus. A phase tells where that wave starts. A taper is a smooth weight used to change from one formula to another.

The periodic field outside a tube contains many waves. Keep a chosen group and put the remainder aside with its own bound. Inside the tube each chosen wave needs a version that stays smooth right down to the sphere. Matching one scalar value at an intermediate radius does not match the whole primitive. For each wave keep the actual difference when joining the formulas. The turning part and the vanishing radial factor fit together near the sphere like two parts of a smooth polynomial. The wave with no oscillation needs separate care.

The waves left out are still present in the real field. A bound on their whole contribution is part of the estimate. Keeping the signs on the chosen terms preserves information where it is affordable. Bounding the rest by size makes the remaining work finite without declaring those terms to be zero. For each spherical average, hold the tangent point fixed. Use the signed normal coordinates in their stated order before taking the projection.

**Evidence status** Analytic. The estimates refer to the prescribed smooth changes of trial. The existence argument for the first width gives no numerical choice of width.

**Do not accidentally conclude** Matching one value does not authorize dropping a boundary difference. The constant mode cannot be obtained by dividing by its frequency.

**Try it** Set $\kappa=\chi=1$ in the three splice coefficients $1-\kappa$, $\kappa-\chi$ and $(1-\chi)\eta_0$.

Answer: The coefficients become $1-1$, $1-1$, and $(1-1)\eta_0$. All vanish, as required for extending the primitive by zero there.

### P21. How much does mixing cost?

**Where we are** Section 4, manuscript lines 326-335. Lesson 5 in the study guide develops the same argument.

See also Passage 37. A Taylor remainder measures what a linear approximation misses. A multiplier here bounds how much that remainder changes for a small change in its input. Torsion measures a failure of the starting geometry to preserve its form under transport. The paper prices the point and transported differences separately, then integrates a common quadratic multiplier from the trial bound to the end of the correction.

**What the passage is doing** A positive integral kernel gives the extra error on the segment of trials. Its mass supplies a factor that vanishes at both endpoints. Imagine replacing a curved graph by the straight chord through its endpoints. Where does the largest allowance for bending enter the estimate?

**In ordinary language** Interpolation joins two choices by varying their weights. An affine combination uses weights with sum one. A nonlinear rule can bend the resulting path away from the straight segment joining its two outputs.

Draw two dots on a curved graph. Connect the dots with a straight line. Halfway between them the line may lie well above the graph. The size of the gap depends on how sharply the graph bends. Here the curved rule takes a form to its dual. A second derivative measures the bend. The equation uses spatial changes of this rule, so the estimate also needs a third derivative. During a spatial test the weight stays fixed. It is allowed to vary with the size that labels the whole space.

Picture a straight ruler resting on the two endpoints of a curved strip. The gap starts and ends at zero. A uniform allowance at the ends alone tells you nothing about the middle. A curvature bound and the distance between the two choices together keep the gap under control throughout.

**Evidence status** Analytic. The estimates refer to the prescribed smooth changes of trial. The existence argument for the first width gives no numerical choice of width.

**Do not accidentally conclude** A straight path of trials rarely gives a straight path of defects. A spatial derivative here does not differentiate the chosen scale.

**Try it** For a mixing weight $t$ between zero and one, where is the multiplier $t(1-t)$ largest?

Answer: Rewrite it as $1/4-(t-1/2)^2$. The maximum is one quarter at the midpoint. At either endpoint the multiplier is zero.

### P22. Join the two changes of prescription

**Where we are** Section 4, manuscript lines 337-351. Lesson 5 in the study guide develops the same argument.

See also Passage 41. A seam is a shared endpoint of adjacent closed parameter intervals. A point tube is the region where the combined change stays below a fixed threshold at every point. It can contain several smaller regions used for separate estimates. The weak energy test gives uniqueness throughout the common point tube for a fixed prescribed trial. The same starting iteration also agrees at shared endpoints.

**What the passage is doing** The first change can use any sufficiently small width from the stated sequence. The second switch stays within one chart and uses the larger endpoint allowances. Track the extra term as the mixing fraction tends to zero. Why can strict slack at one endpoint buy an entire interval of valid mixtures?

**In ordinary language** A strict margin is the positive difference between a limit and a guaranteed ceiling below it. A continuous quantity with a strict margin stays below the limit on some neighborhood. The argument need not give the width of that neighborhood.

At the first change the signed method works with room to spare at a particular size. Shorten a proposed interval by halves until the same tests work throughout it. Smooth dependence ensures that such a choice exists. Use the middle third to change methods, leaving the choice fixed near either end. At the later change only the outer joining weight varies. The effect at the center then stays fixed. In both cases compare the extra cost of mixing against the room between the two endpoint estimates. This controls the whole change.

If the two endpoint estimates were identical, even a small extra cost could spoil the intended allowance. Here the better endpoint leaves enough room to absorb the cost as its weight increases. The proof compares the rate of that saving with the possible rate of growth of the extra error.

**Evidence status** Analytic. The estimates refer to the prescribed smooth changes of trial. The existence argument for the first width gives no numerical choice of width.

**Do not accidentally conclude** The first width has no reported numerical value. Matching error bounds would not establish equality of the two fields at a shared endpoint.

**Try it** Suppose the less costly endpoint has bound $b$, the other has $c$, and the mixing coefficient is $e$ with $b+e<c$. Check the combined bound.

Answer: Subtract $c$ from $(1-t)c+tb+t(1-t)e$. The result is $t(b-c+(1-t)e)\le0$ for $e\ge0$ and $0\le t\le1$.

## What the source tells the inverse

### P23. Three responses to three questions

**Where we are** Section 5, manuscript lines 353-364. Lesson 6 in the study guide develops the same argument.

See also Passage 29. A matrix bound uses one row of coefficients for each output. Multiply every coefficient by the corresponding input bound, then add. For nonnegative coefficients, raising an input ceiling can only raise the result. The late comparison applies only with the specified cell condition. The proof later checks that condition for the update and for changes between updates.

**What the passage is doing** The paper distinguishes the trial size, its equation defect, the first linear response, and the radius allowed for the entire correction. Choose a different load with the same maximum. Which response bound can you still apply before learning where the new load is concentrated?

**In ordinary language** An ordinary inverse estimate covers every allowed source of bounded point size. A marked estimate uses extra information about this particular source. A differentiated inverse receives its source through a derivative of the test field in the weak equation.

Imagine two loads with the same largest value. One stays large across the room. The other is large only in a small corner. A rule that knows just the largest value must allow for either case. A rule that also knows where the second load is large can sometimes do better. Here the prescribed trial supplies such a load. Once the update starts, a different source changes with the correction. The sharper bound for the first load cannot simply be reused. The equation determines which estimate belongs at each step.

The first two estimates both concern an ordinary source in the equation. They differ in what is known about that source. The third changes the way the source enters. Keeping those two distinctions separate helps when a table gives several numbers that all appear to measure the effect of a solve.

**Evidence status** Analytic. The numerical comparison uses the trial for this exact parameter group. Its support, cell normalization, and ordinary response must be justified before the arithmetic applies.

**Do not accidentally conclude** Multiplying a defect by the wrong inverse can understate the response. The last column in the trial table is a separate bound on the full displacement.

**Try it** Let the trial and its defect have bounds $w,d$. Give the ordinary estimate after one linear response and the displacement estimate with correction radius $r$.

Answer: The triangle inequality gives $w+Kd$ for the first and $w+r$ for the second. The two bounds answer different questions.

### P24. Read the strict trial table

**Where we are** Section 5, manuscript lines 366-387. Lesson 6 in the study guide develops the same argument.

See also Passage 39. A weighted norm can give one measurement extra weight. Here take the larger of the physical norm and a fixed multiple of the cell norm. A contraction reduces every pairwise distance by a common factor strictly below one. The image uses its separate cell radius. The difference estimate uses a maximum and converts back after forty steps. The reported trial, displacement, and slope maxima differ.

**What the passage is doing** The late groups use a shared trial allowance for the displacement calculation. The individual values remain in the ordinary trial comparison. Cover the last column of the table. Can the remaining numbers alone tell you how far the final solution moves from the background?

**In ordinary language** An upper bound is a ceiling that the actual quantity cannot exceed. A strict comparison requires room below its target. In the trial table most entries use millionths, so a printed unit stands for one part in a million.

Read one row across before comparing rows. First check the trial and the defect against their own limits. Multiply the defect by the ordinary coefficient. Add the trial size and compare against the common threshold in the same units. Then look at the last column. That column uses a bound from the nonlinear argument. Its largest value can occur somewhere else. A small value in the last column cannot make up for a failed trial check. Both tests are required over the full range of the row, including its ends.

Watch the units when you read a slash. The entries on its two sides tell you an estimate and its allowed ceiling. Dividing them would make a ratio that cannot be added to an entry measured in millionths. Read the heading again before you carry a value into a new column.

**Evidence status** Analytic. The numerical comparison uses the trial for this exact parameter group. Its support, cell normalization, and ordinary response must be justified before the arithmetic applies.

**Do not accidentally conclude** The ordinary coefficient is dimensionless in the table. Rounding a cost to the threshold can hide a strict failure or a strict pass.

**Try it** Use the final row's $w=28.9$ and $d=8.916$ in millionths, with $K=52$. Test $w+Kd$ against the strict limit of $500$.

Answer: The calculation gives $28.9+52(8.916)=492.532$. Subtracting from $500$ leaves $7.468$ millionths. The displacement in this row is bounded separately by $242.9$ millionths.

### P25. Recover the load in the right units

**Where we are** Section 5, manuscript lines 389-408. Lesson 6 in the study guide develops the same argument.

See also Passage 28. An envelope gives a ceiling that may vary with position. A cumulative ceiling covers everything up to the named radius. An individual ceiling covers just one specified interval and can decrease as the radius grows. The proof uses local information for the marked response and a different weighted sum for heat. The first inner interval belongs in the heat sum too.

**What the passage is doing** The signed sums preserve phase before taking norms. Shell volumes and the size of a lifted cell convert local estimates to an integral bound. Keep one squared integral and its square root side by side. If you count more copies of a cell, do both columns grow at the same rate?

**In ordinary language** A cell is a repeating region whose copies fill a larger space. A root mean square comes from integrating a square, dividing by a volume, and taking the square root. Here a fixed reference volume can replace the actual cell volume.

Cut each circle of the covering space into two halves. Independent choices of halves give many copies of one small cell. For an invariant field each copy contributes equally to the integral of its squared size. Passing to the quotient removes another factor. Keep track of whether the number you have is an integral of a square or its square root. These scale differently under copying. The table also describes a smaller central region where the largest value has a better bound. This extra information belongs to the same physical source.

The reference volume is chosen large enough to cover the actual cell. A field of constant size then has a normalized square average no bigger than that size squared. A field confined to a small part can have a much smaller average while reaching the same point value somewhere inside.

**Evidence status** Analytic. The numerical comparison uses the trial for this exact parameter group. Its support, cell normalization, and ordinary response must be justified before the arithmetic applies.

**Do not accidentally conclude** The smaller central number is unsafe outside its stated radius. The factor for an integral of squares is too large for its square root.

**Try it** Convert a cell integral of one squared unit to the quotient integral, then take the norm.

Answer: The covering torus has $2^7=128$ cells and quotient degree eight. The squared integral becomes $128/8=16$. The corresponding norm is four.

### P26. Recover a mixed derivative from its partner

**Where we are** Section 5, manuscript lines 410-429. Lesson 6 in the study guide develops the same argument.

See also Passage 27. A profile is a positive test function of the radius. An annulus is the region between two spheres. Dividing a field size by a falling profile makes a value near the outer edge count more. The argument bounds the ratio on the whole annulus by comparing at both faces. The added error enters twice and keeps its full size.

**What the passage is doing** The mixed identity uses boundedness at the bolt and keeps the tangent derivative. It relates two normal components of one solution. A bounded primitive supplies the lower endpoint. Let the data stay constant as the observation radius approaches the central sphere. What happens to the width of the integration interval?

**In ordinary language** A trace is the value of a field on a boundary. An angular average adds over directions around a sphere while holding the position along the tube fixed. A mixed term carries both a normal and a tangent direction.

Two combinations of the same unknown occur in the derivative. They differ in the sign of one term. Use the combination with the plus sign to find an integral for that term. The value at the sphere fixes the constant of integration. Substitute the result in the other combination. The part involving changes along the tube remains, since averaging around the sphere never averages along the tube. This is one reason a bound for the whole space cannot replace the estimate at a fixed tangent point. The signs and weights matter together.

To fix an integration constant you need information at one end. Near the sphere the angular direction in question shrinks. Its dual grows, so a bounded mixed form forces the corresponding coefficient to vanish there. That geometric condition is what removes the potentially free term from the integral formula.

**Evidence status** Analytic. The numerical comparison uses the trial for this exact parameter group. Its support, cell normalization, and ordinary response must be justified before the arithmetic applies.

**Do not accidentally conclude** A radial average could erase tangent information. Omitting the lower endpoint in the integral can insert a spurious free constant.

**Try it** For a constant vector $h$, evaluate $4R^{-4}\int_a^R t^3 h\,\mathrm dt$.

Answer: The integral is $(R^4-a^4)h/4$. After multiplication it becomes $(1-(a/R)^4)h$. Its coefficient vanishes at the bolt and is positive farther out.

### P27. How a boundary controls an annulus

**Where we are** Section 5, manuscript lines 431-467. Lesson 6 in the study guide develops the same argument.

See also Passage 30. A product model treats directions along the tube and directions across it as separate parts of one space. The complete model extends the normal part outward without a cutoff. A compact space instead has finite extent. The comparison bounds the change of operator, projection, and load. It also covers short paths whose endpoints lie on opposite sides of a dividing radius.

**What the passage is doing** The argument bounds the ratio on the whole annulus by comparing at both faces. The added error enters twice and keeps its full size. Write the original field as the sum of a known part and a remainder. At which two stages can the known part have the unfavorable sign?

**In ordinary language** A profile is a positive test function of the radius. An annulus is the region between two spheres. Dividing a field size by a falling profile makes a value near the outer edge count more.

First take away one part of the solution whose size is known. The equation for what remains still has a term from the curvature of the space. That term depends on the original field. Add the known size to the length of the remainder. By the triangle rule this new quantity bounds the whole field. It can also be at most twice the known size above that field. We can now compare it with the profile. A positive peak of their ratio in the interior would give opposite signs for the same derivative test. This leaves the two edges to check.

There is a catch when the remainder vanishes. A length can have a corner at zero, so the usual test with two derivatives may fail. At that point the added size is all that remains. Divide it by the smallest permitted value of the profile. This gives the direct estimate needed for that case. The point, path, exterior and annular bounds must hold at the same stage. A first equality in any one has to be ruled out. The error for the removed part stays fixed as the load grows.

**Evidence status** Analytic. The numerical comparison uses the trial for this exact parameter group. Its support, cell normalization, and ordinary response must be justified before the arithmetic applies.

**Do not accidentally conclude** Subtracting a known solution does not cancel the curvature of the original field. Scaling both boundary bounds does not scale the added error.

**Try it** Take a boundary value at most $3$ for the original norm. If the part removed costs at most $1/5$, how large can the augmented norm be there?

Answer: Removing the part gives at most $3+1/5$. Adding the allowance gives $3+2/5=17/5$. Charging it just once would miss the cost of subtraction.

### P28. Use radial bounds where they apply

**Where we are** Section 5, manuscript lines 469-486. Lesson 6 in the study guide develops the same argument.

See also Passage 27. A profile is a positive test function of the radius. An annulus is the region between two spheres. Dividing a field size by a falling profile makes a value near the outer edge count more. The argument bounds the ratio on the whole annulus by comparing at both faces. The added error enters twice and keeps its full size.

**What the passage is doing** The proof uses local information for the marked response and a different weighted sum for heat. The first inner interval belongs in the heat sum too. Suppose you move a shell of fixed thickness outward. What happens to its weighted volume, and what would a width-only rule predict instead?

**In ordinary language** An envelope gives a ceiling that may vary with position. A cumulative ceiling covers everything up to the named radius. An individual ceiling covers just one specified interval and can decrease as the radius grows.

Walk outward from a sphere and list the worst value seen so far. That running list can never go down. Now write the worst value in each short stretch separately. After a peak, those local numbers can become much smaller. If a calculation needs an upper bound for the whole inner ball, a late small entry would be dangerous. For an integral, however, using each local value on its own stretch can save a great deal. The width of a shell in the fourth power of radius determines the weight for this calculation.

A useful check is to swap the estimates on two unequal shells. The list of numbers would look just as good if sorted by size. Yet the weighted integral could change. This is why the radial labels are part of the data, even when the only reported answer is a single number.

**Evidence status** Analytic. The numerical comparison uses the trial for this exact parameter group. Its support, cell normalization, and ordinary response must be justified before the arithmetic applies.

**Do not accidentally conclude** A small outer entry cannot replace the cumulative maximum. Forgetting the central contribution makes a positive sum too small.

**Try it** Integrate the radial weight $R^3/8$ over a shell with radii $l,r$.

Answer: An antiderivative is $R^4/32$, so the weight is $(r^4-l^4)/32$. Replacing it by $(r-l)^4/32$ would lose the terms involving the inner radius.

## Which error belongs to the integral?

### P29. Check the source before using a matrix

**Where we are** Section 5, manuscript lines 488-508. Lesson 7 in the study guide develops the same argument.

See also Passage 39. A weighted norm can give one measurement extra weight. Here take the larger of the physical norm and a fixed multiple of the cell norm. A contraction reduces every pairwise distance by a common factor strictly below one. The image uses its separate cell radius. The difference estimate uses a maximum and converts back after forty steps. The reported trial, displacement, and slope maxima differ.

**What the passage is doing** The late comparison applies only with the specified cell condition. The proof later checks that condition for the update and for changes between updates. Start with only the height of a source. Can a narrow spike and a broad plateau of that height have very different integrals of their squares?

**In ordinary language** A matrix bound uses one row of coefficients for each output. Multiply every coefficient by the corresponding input bound, then add. For nonnegative coefficients, raising an input ceiling can only raise the result.

The first input controls size at any one point. The second controls change along a short path. A later estimate needs a third test on the very same field. The total square over a small repeating cell must be tiny compared with the chosen size allowance. It is possible for a field to be small at each point yet fail that extra test. Keep the volume under the square root when converting the integral. If the point allowance is zero everywhere, the field vanishes. Handle that case before dividing by the allowance.

A row can be tested by setting just one of the input allowances to zero. This tells you which coefficient measures change and which measures size. The test is algebraic. An actual field with point size zero has no variation either, so that special case needs no analytic division.

**Evidence status** Analytic. The response estimates use the physical comparison to the product together with bounds on space, time, and the errors of finite calculation.

**Do not accidentally conclude** A point ceiling alone does not force concentration. The full compact load must remain in the test even if one component vanishes on a local model.

**Try it** Let the point allowance be $u=1$ and the normalized cell norm be $1/100$. Is the late condition satisfied?

Answer: No. Multiplication by $550$ gives $5.5>1$. A point bound could still be true, but the conditional estimate at this allowance cannot be used.

### P30. Match the equations near a sphere

**Where we are** Section 5, manuscript lines 510-514. Lesson 7 in the study guide develops the same argument.

See also Passage 31. An orbit here is the set reached by rotating the normal direction at a fixed radius. Averaging its squared values uses total angular weight one. A mean-value estimate bounds a central value using information from a surrounding region. This comparison concerns the first ten pieces of the penultimate group. The energy estimate for zero boundary tests is used only where the tests have that property. On the grid of $1000$ cells, the five tests use $260$, $160$, $90$, $40$ and $10$ cells. The rounded table contains all of them. Count positive overlap only.

**What the passage is doing** The comparison bounds the change of operator, projection, and load. It also covers short paths whose endpoints lie on opposite sides of a dividing radius. Imagine following a shortest path until the first instant it could leave the model region. How much length would the escape require?

**In ordinary language** A product model treats directions along the tube and directions across it as separate parts of one space. The complete model extends the normal part outward without a cutoff. A compact space instead has finite extent.

Use a simpler space where the central geometry agrees exactly. A local source can be copied there, while distant pieces must be cut away or limited. Check where the two right sides agree after this change. On that shared inner region their difference vanishes. Subtracting the solutions then gives an equation with no local forcing there. That does not force the difference to vanish. The outside world can still affect it through values on the surrounding boundary. A separate estimate on this difference is what permits the use of the simpler model.

The clipped source is useful because its size away from the central region can be controlled. Cutting a field sharply can also create a jump. A method that silently assumes smoothness across the cut could miss an error. The proof keeps a common local comparison when it subtracts the two responses.

**Evidence status** Analytic. The response estimates use the physical comparison to the product together with bounds on space, time, and the errors of finite calculation.

**Do not accidentally conclude** Solving on the larger model alone leaves the compact correction open. A comparison at both endpoints can miss the intervening path.

**Try it** At the largest size, a path starts at radius $0.04650$ and has length at most $a/40$. Use $|\mathrm dR|\le1$ in the product region. How far can it reach?

Answer: It stays at or below $0.04675<0.05$. The bound holds up to any first exit and prevents that exit. There is still a distance of at least $0.00325$ to the outer face.

### P31. Estimate all angles at one tangent point

**Where we are** Section 5, manuscript lines 516-538. Lesson 7 in the study guide develops the same argument.

See also Passage 26. A trace is the value of a field on a boundary. An angular average adds over directions around a sphere while holding the position along the tube fixed. A mixed term carries both a normal and a tangent direction. The mixed identity uses boundedness at the bolt and keeps the tangent derivative. It relates two normal components of one solution. A bounded primitive supplies the lower endpoint.

**What the passage is doing** This comparison concerns the first ten pieces of the penultimate group. The energy estimate for zero boundary tests is used only where the tests have that property. On the grid of $1000$ cells, the five tests use $260$, $160$, $90$, $40$ and $10$ cells. The rounded table contains all of them. Count positive overlap only. Keep the tangent coordinate fixed as you average over angles. What would be lost if you also averaged over nearby tangent coordinates?

**In ordinary language** An orbit here is the set reached by rotating the normal direction at a fixed radius. Averaging its squared values uses total angular weight one. A mean-value estimate bounds a central value using information from a surrounding region.

Imagine shrinking a ball inside a larger ball. Solve a new problem with zero boundary values on each smaller region using the part of the source present there. Subtract successive solutions. Inside the smaller region the sources match, so their difference is harmonic. The energy splits in a useful way because the smaller solution vanishes on its boundary. Once the ball is small enough it misses the source altogether. The remaining solution can be treated by the same method. At each stage the angular average keeps the position along the tube fixed.

The smallest region carries the least room for averaging. A bound drawn from the entire domain can therefore be costly if used there directly. Subtracting at a sequence of scales lets larger terms use the larger regions. Only the smaller local contributions have to use the smallest regions.

**Evidence status** Analytic. The response estimates use the physical comparison to the product together with bounds on space, time, and the errors of finite calculation.

**Do not accidentally conclude** Nested source regions need not be disjoint. An average also taken over tangent positions would lose the required observation at one point.

**Try it** The center is at $R=0.045$. The last open ball has radius $0.005$ and the source starts at $0.05$. Does the ball meet it?

Answer: No. Inside the open ball the radial increase is strictly less than $0.005$. Even at the closed edge, radial distance costs more than the coordinate change here. The open ball alone suffices for the source test.

### P32. Count time panels without losing units

**Where we are** Section 5, manuscript lines 540-561. Lesson 7 in the study guide develops the same argument.

See also Passage 34. A tail is the part of an integral beyond a chosen cutoff. A terminal observation is a separate value used to estimate that part. The spatial exterior is what lies outside a finite list of radii, even at a fixed time. The argument covers every pole and component. The restored radial exterior enters before squaring, while the omitted angular contribution has its own squared term.

**What the passage is doing** The table lays out the finite time intervals for seven observations with three components each. The remaining short times and the tail require additional arguments. Trace the right endpoint of the last panel. Does one more observation there give you another stretch of time over which to integrate?

**In ordinary language** A pole is a location where the heat response is observed. A panel is a finite interval of integration in heat time. In bolt units one length unit is the scale of the inserted sphere, and time scales as length squared.

Imagine looking at the same diffusion process through lenses of different strength. Magnifying lengths changes the clock needed to describe spreading. The paper gives the panel times on the model whose size is fixed. To go back to the original space use the square of the scale. Follow one observation point and one component at a time. The right end of each panel is the left end of the next. Each increase in time is positive. Different observation points can need different starts and stops. The time outside those ends still matters.

A fourfold increase in time gives a simple consistency check. The end of one piece becomes the next start. After several pieces the end must be the starting time multiplied by four once for each piece. This checks the schedule independently of the sizes of any errors on those pieces.

**Evidence status** Analytic. The response estimates use the physical comparison to the product together with bounds on space, time, and the errors of finite calculation.

**Do not accidentally conclude** Panel counts do not include a separate interval for the last observation. A model time cannot be inserted as a physical time without rescaling.

**Try it** For each of three components the pole counts are $7,7,7,6,5,4,3$. Find the total. At the last pole start at $12.5$ and multiply time by four per panel. Where does it end?

Answer: The count is $3(3\cdot7+6+5+4+3)=117$. At the last pole $12.5\cdot4^3=800$, in bolt time.

### P33. Keep one trial for both estimates

**Where we are** Section 5, manuscript lines 562-572. Lesson 7 in the study guide develops the same argument.

See also Passage 45. A witness is a particular candidate that lets a reader test an inequality. It need not be the original candidate if the proof accepts any finite candidate meeting the full error test. Both calculations must use the one being tested. The residual argument applies to finite candidates under the stated mesh and execution assumptions. A fresh stored candidate and a historical temporary value have separate provenance.

**What the passage is doing** The formula for the trial uses the real part of a weighted sum over the stated shifts. An additional shift controls error outside that sum. Choose an endpoint instead of the center as the representative. How much more error would you have to allow at the opposite end?

**In ordinary language** A dyadic midpoint is a center value represented by an integer times a power of two. A residual measures the error left when a proposed solution is put into its equation. The midpoint and its uncertainty play different roles.

At each chosen time the program combines several computed answers into one interval. Keep the midpoint as a concrete trial and charge the radius as error. In the central block of the third component a steady part was left out. Restore this harmonic part once, take a new midpoint and include both rounding and interpolation errors. Use that very same trial to add the signed values at all the chosen times. A reflection has to transform the source and the target together. Otherwise the error can refer to a different approximation from the one used in the sum. The separate terminal estimate uses its own norm before this addition and must include the radial exterior.

Think about a pair of records with the same value at the center of a mesh and different values at an edge. An integral using one record cannot be checked by a residual for the other unless their difference is also bounded. The identity has to hold at every active entry.

**Evidence status** Analytic. The response estimates use the physical comparison to the product together with bounds on space, time, and the errors of finite calculation.

**Do not accidentally conclude** Counting the extra shift as a term changes the trial. Keeping the midpoint while dropping the radius would leave a missing error contribution.

**Try it** Take the interval $[3/8,5/8]$. What value and what worst error remain when you retain its center?

Answer: The center is $1/2$ and the radius is $1/8$. Using $3/8$ as the trial instead could require an error of $1/4$ at the opposite endpoint.

### P34. Continue past the final heat panel

**Where we are** Section 5, manuscript lines 574-578. Lesson 7 in the study guide develops the same argument.

See also Passage 33. A dyadic midpoint is a center value represented by an integer times a power of two. A residual measures the error left when a proposed solution is put into its equation. The midpoint and its uncertainty play different roles. The formula for the trial uses the real part of a weighted sum over the stated shifts. An additional shift controls error outside that sum.

**What the passage is doing** The argument covers every pole and component. The restored radial exterior enters before squaring, while the omitted angular contribution has its own squared term. Think of two contributions along the same axis and a third at right angles. Which two must be added before you use a right triangle?

**In ordinary language** A tail is the part of an integral beyond a chosen cutoff. A terminal observation is a separate value used to estimate that part. The spatial exterior is what lies outside a finite list of radii, even at a fixed time.

Stopping a calculation at a large radius leaves some space out. Stopping at a late time also leaves some time out. These omissions are different. Restore the missing outside part of the exceptional radial value first. Only then combine it with a bound on omitted angular components. A separate observation related to a node of the last panel supplies information for the future evolution. Its role is to control the tail. It adds no new length to the list of panels. This distinction also matters when checking how many integrations were performed.

Even an accurate value inside the last panel does not describe all future times by itself. A further decay estimate is needed to turn that observation into an integral bound. The exceptional part needs special care because its behavior far from the center can differ from the other angular pieces. On the special panels, put back the harmonic part and round again. Both the integral and the residual must follow that choice.

**Evidence status** Analytic. The response estimates use the physical comparison to the product together with bounds on space, time, and the errors of finite calculation.

**Do not accidentally conclude** A finite radial norm can miss a positive contribution. Counting the terminal observation as another full panel would count part of the time twice.

**Try it** For a finite bound of three, a radial exterior of one, and a perpendicular omission of three, compare restoring the exterior first with treating all three as perpendicular.

Answer: Restore the radial value first. The result is $\sqrt{(3+1)^2+3^2}=5$. Treating all three terms as perpendicular would give $\sqrt{19}<5$, which is unsafe.

### P35. Where cancellation is allowed

**Where we are** Section 5, manuscript lines 580-584. Lesson 7 in the study guide develops the same argument.

See also Passage 33. A dyadic midpoint is a center value represented by an integer times a power of two. A residual measures the error left when a proposed solution is put into its equation. The midpoint and its uncertainty play different roles. The formula for the trial uses the real part of a weighted sum over the stated shifts. An additional shift controls error outside that sum.

**What the passage is doing** In the retained part, add the signed contributions before taking a norm. Other columns have their own error bounds. The projected trial and residual must use the same coefficients. Separate the signs of the proposed values from the unknown signs of their errors. Which signs can you use to lower an upper bound?

**In ordinary language** A signed sum keeps the positive and negative contributions together before taking an absolute value. An integration domain is the set over which values are added. A bound on a larger domain is useful here because the final integrand is nonnegative.

Write each true value as a proposed value plus an error. Add all the proposed values with their weights. Only now take the size of this first sum. For the errors use a safer rule. Take each size separately and add using the positive weights. Finally compare the regions of integration. The first term can be integrated over a larger region because it is already nonnegative. The error calculation must still cover the original region. This order keeps the useful offsets between different times without relying on any offset between unknown errors.

The measure matters as much as the region. Changing the radial coordinate changes the weight assigned to each short interval. Angular averaging also fixes how often each direction enters the squared integral. A sum that forgets either weight could give the wrong size even with the right trial at every point.

**Evidence status** Analytic. The response estimates use the physical comparison to the product together with bounds on space, time, and the errors of finite calculation.

**Do not accidentally conclude** An unsigned sum at the start can lose useful cancellation. Extending the trial region is unsafe if it still misses even one required strip.

**Try it** Give two proposed values $3,-2$ equal unit weights, with an error of at most $1/4$ on each. Bound the sum in absolute value.

Answer: The signed trial sum has size one. The errors add at most one half, so the result is at most $3/2$.

## Why the update converges

### P36. Scale the change of the starting form

**Where we are** Section 6, manuscript lines 585-590. Lesson 8 in the study guide develops the same argument.

See also Passage 3. Parallel transport moves a value along a path without turning it in a moving frame that follows the metric. A chord here means a shortest path of positive length within the chosen cutoff. A seminorm can vanish on a nonzero field. The norm adds the worst point value and the worst weighted difference along every allowed minimizing path in the background metric.

**What the passage is doing** The list of squared torsion bounds yields an allowance for changes in the starting field along a short path. This allowance enters the second table and the nonlinear estimate. Check the units of a squared rate before pricing a change along a path. Where must the square root enter before multiplying by length?

**In ordinary language** A torsion bound here limits the failure of the background to be parallel. It gives a bound on the rate of change in each unit direction. To bound the change over a short path, multiply that rate by a length.

A walking speed limits the distance traveled in a given time. In this comparison the distance along a path takes the role of time, and the quantity changing is a transported form. A uniform rate multiplied by the longest permitted path gives a safe upper bound. The square root weight on shorter paths still leaves the product bounded by that same amount. Each row uses the largest scale in its group for the length. Combining two separate upper bounds can be conservative even when neither is attained at the same place.

Near the filled sphere the starting form is already parallel. Farther out the joining formula introduces a small error. A single bound for the whole space must cover the second region as well. A test made only on the exact inner product would report zero and miss the source of the variation.

**Evidence status** Analytic. The invariant sets and contraction follow from the supplied inverse estimates on the stated fields. Arithmetic alone does not establish those input estimates.

**Do not accidentally conclude** Squaring a torsion bound and using it as a rate changes the units. A reference core radius cannot replace the physical chord length.

**Try it** For the last group, square $0.00227$ and compare it with $51520\cdot 10^{-10}$. At scale $1/100$, what bound on the change results in millionths?

Answer: The square is $0.0000051529$, above $0.000005152$. Multiply the rate by $1/4000$ and then by $10^6$. The result is $0.5675$, inside the common allowance of $0.62$.

### P37. Integrate a changing slope

**Where we are** Section 6, manuscript lines 592-596. Lesson 8 in the study guide develops the same argument.

See also Passage 38. An invariant set for an update is a set the update sends into itself. A radius is an allowed upper bound on a norm. A Lipschitz bound limits the ratio of output separation to input separation for every pair of inputs. The table gives radii and ceilings for their images, followed by a separate bound on differences. The number of updates in that last test varies.

**What the passage is doing** The paper prices the point and transported differences separately, then integrates a common quadratic multiplier from the trial bound to the end of the correction. Sketch a parabola over an interval and a rectangle at the midpoint height. On which side of the exact integral does the rectangle fall?

**In ordinary language** A Taylor remainder measures what a linear approximation misses. A multiplier here bounds how much that remainder changes for a small change in its input. Torsion measures a failure of the starting geometry to preserve its form under transport.

A small correction starts at a trial that is already some distance from the background. As the correction grows, the slope bound for the nonlinear term can grow too. Add up the changing bound along the whole step. The result is an area under a curve. Using the slope just at the start could give too small an area. Even using the midpoint alone misses some area when the formula curves upward. For changes along a short path on the space, the starting field itself can vary and must be included in the estimate.

There is also a choice of starting size in the integral. A common larger trial allowance can safely make the increasing slope estimate larger. This is useful when several pieces share one calculation. It gives no reason to use that larger allowance in a different test with its own individual entries.

**Evidence status** Analytic. The invariant sets and contraction follow from the supplied inverse estimates on the stated fields. Arithmetic alone does not establish those input estimates.

**Do not accidentally conclude** The measuring star stays fixed under background transport, while the starting field can change. The final trial rows use a common allowance in this calculation.

**Try it** Integrate $z^2$ from zero to a positive $q$ and compare the result with the midpoint rectangle.

Answer: The integral is $q^3/3$ and the rectangle is $q^3/4$. Their difference is $q^3/12$. A quadratic coefficient $75/8$ therefore adds $25q^3/32$.

### P38. Make sure the next step stays inside

**Where we are** Section 6, manuscript lines 598-623. Lesson 8 in the study guide develops the same argument.

See also Passage 40. The closure of a set contains every limit reached by a convergent sequence from it. A complete space contains the limits of all sequences whose terms eventually get arbitrarily close to one another. A fixed point of an update stays put. The argument uses the closure of the smooth admissible inputs. It does not require an approximation theorem for every field with finite physical norm.

**What the passage is doing** The table gives radii and ceilings for their images, followed by a separate bound on differences. The number of updates in that last test varies. Put each output beside the allowance for the same quantity. What could go wrong if you checked only the sum of all the outputs?

**In ordinary language** An invariant set for an update is a set the update sends into itself. A radius is an allowed upper bound on a norm. A Lipschitz bound limits the ratio of output separation to input separation for every pair of inputs.

Draw a rectangle. Let the horizontal axis measure the greatest size at any point and the vertical axis measure the greatest weighted change. A single total could hide an excessive value along one axis. Check each coordinate of the possible output against its own side of the rectangle. In later ranges add a third direction for the cell measurement. A different calculation compares two possible inputs. If that comparison shrinks all separations by the same factor below one, repeated updates draw the inputs together. Keeping every update inside is still necessary.

A simple picture is a rule that halves a number and then adds a large constant. It halves every separation. Yet it can send a whole small interval far outside itself. The paper checks both properties so the shrinking estimate can be used again on the next step without leaving its domain.

**Evidence status** Analytic. The invariant sets and contraction follow from the supplied inverse estimates on the stated fields. Arithmetic alone does not establish those input estimates.

**Do not accidentally conclude** A contraction on part of a space need not stay in that part. The last column does not always refer to a single update.

**Try it** Compare the late image bounds $135.29005,52.24761,0.17006$ with their respective radii $150,64,0.2$, in millionths.

Answer: The remaining amounts are $14.70995$, $11.75239$, and $0.02994$ millionths using the printed figures. All three are positive. The integral coordinate has the least room.

### P39. Use one test for an image and another for differences

**Where we are** Section 6, manuscript lines 625-638. Lesson 8 in the study guide develops the same argument.

See also Passage 29. A matrix bound uses one row of coefficients for each output. Multiply every coefficient by the corresponding input bound, then add. For nonnegative coefficients, raising an input ceiling can only raise the result. The late comparison applies only with the specified cell condition. The proof later checks that condition for the update and for changes between updates.

**What the passage is doing** The image uses its separate cell radius. The difference estimate uses a maximum and converts back after forty steps. The reported trial, displacement, and slope maxima differ. Imagine two fields with identical sharp peaks and distinct small backgrounds. What sort of field is left after the peaks cancel?

**In ordinary language** A weighted norm can give one measurement extra weight. Here take the larger of the physical norm and a fixed multiple of the cell norm. A contraction reduces every pairwise distance by a common factor strictly below one.

Two fields can each have a large peak on the same small patch. Subtract them and the peaks might cancel. The remaining difference can now spread over a much larger fraction of the cell. You cannot assume that the ratio of average size to peak size stayed small. Instead choose an allowance that dominates both the physical size and the weighted cell size of the difference. This supplies the missing test. Work in that same norm for the entire sequence of updates, then convert the answer back to the original physical norm once.

Pay attention to which norm appears in the final statement. The extra weight makes an intermediate estimate possible, and the two norms dominate each other up to a fixed factor. This factor can be large. After enough steps the accumulated shrinkage can cover it while still giving a strict decrease.

**Evidence status** Analytic. The invariant sets and contraction follow from the supplied inverse estimates on the stated fields. Arithmetic alone does not establish those input estimates.

**Do not accidentally conclude** Subtracting two allowed fields can spoil a ratio test. Repeating the conversion cost at every update changes the contraction estimate.

**Try it** Check $550H<p$ with $H=0.2$ and $p=150$ in millionths. Then bound the physical factor after forty steps using $0.69$.

Answer: The first test gives $110<150$. Exact integer comparison gives $550(69/100)^{40}<1/5000$. The first result is for an image and the second for differences.

## From a fixed point to a smooth family

### P40. Pass from repeated updates to a solution

**Where we are** Section 7, manuscript lines 640-644. Lesson 9 in the study guide develops the same argument.

See also Passage 41. A seam is a shared endpoint of adjacent closed parameter intervals. A point tube is the region where the combined change stays below a fixed threshold at every point. It can contain several smaller regions used for separate estimates. The weak energy test gives uniqueness throughout the common point tube for a fixed prescribed trial. The same starting iteration also agrees at shared endpoints.

**What the passage is doing** The argument uses the closure of the smooth admissible inputs. It does not require an approximation theorem for every field with finite physical norm. If the repeated update fixes one field, apply the single update once more. Why is the resulting field still eligible for the uniqueness test?

**In ordinary language** The closure of a set contains every limit reached by a convergent sequence from it. A complete space contains the limits of all sequences whose terms eventually get arbitrarily close to one another. A fixed point of an update stays put.

Start with no correction. Every update of a smooth allowed field stays in the chosen region. The estimates bring later terms close together and define the update on limits. Even if only a block of many updates contracts, that block has just one fixed point in the region. Apply one more update to this point. The block and the single update commute, since both use the same rule. The new point is then also fixed by the block. Uniqueness forces it to equal the old point. The original equation is recovered by passing to the limit.

There is no claim that every rough field of finite size can be approximated by smooth ones in the same norm. Taking just the limits of the smooth fields used in the construction avoids needing that claim. The starting zero correction already belongs to this smaller collection of admissible inputs.

**Evidence status** Analytic. Energy, elliptic regularity, and the geometric identities each contribute to the conclusion. The uniqueness argument uses the fixed trial in the common point tube.

**Do not accidentally conclude** A bounded sequence alone need not converge. A periodic point of a general update need not be fixed after one step without the uniqueness argument.

**Try it** Let $F^{40}(h)=h$. Evaluate $F^{40}(F(h))$ and explain the role of invariance.

Answer: This is $F(F^{40}(h))=F(h)$. Invariance puts $F(h)$ in the set where the block has a unique fixed point. Hence $F(h)=h$.

### P41. Why the solutions agree at every join

**Where we are** Section 7, manuscript lines 646-654. Lesson 9 in the study guide develops the same argument.

See also Passage 43. An implicit function solves an equation for one variable as a function of another. The local theorem used here needs a smooth equation and an invertible linear response in the variable being solved for. The parameter argument gives smooth local branches through switches and endpoints. It uses the actual prescribed family of fields, with the estimates already in force.

**What the passage is doing** The weak energy test gives uniqueness throughout the common point tube for a fixed prescribed trial. The same starting iteration also agrees at shared endpoints. At a join, identify the data that both solutions share. Which part of the comparison would fail if the two gauges were different?

**In ordinary language** A seam is a shared endpoint of adjacent closed parameter intervals. A point tube is the region where the combined change stays below a fixed threshold at every point. It can contain several smaller regions used for separate estimates.

The bounds to the left of a seam can be quite different from the bounds to the right. One side might use a single radius while the other uses several. Comparing the lists is a poor way to identify solutions. Instead check that the actual trial and the equation are the same right at the join. Both candidates then lie in a common region where a much weaker measure of difference already forces equality. Once their differentials agree, the energy inequality also fixes the primitive. This argument applies at both changes of recipe.

A useful second check follows the construction from zero. If both sides start with the same field and apply the same rule, every finite step agrees. The proof can therefore use different bounds for the very same sequence. Changing the trial at the join would break this simple check.

**Evidence status** Analytic. Energy, elliptic regularity, and the geometric identities each contribute to the conclusion. The uniqueness argument uses the fixed trial in the common point tube.

**Do not accidentally conclude** Small bounds in different gauges need not give identical forms. Agreement of values at one parameter alone does not give matching derivatives.

**Try it** If a nonnegative distance $D$ between solutions satisfies $D\le D/1000$, what possibilities remain?

Answer: Subtracting gives $(999/1000)D\le0$, hence $D=0$. Both solutions use the same update inside the tube where this energy test applies. Comparing two different update rules would introduce another term.

### P42. Get derivatives from the equation

**Where we are** Section 7, manuscript lines 656-669. Lesson 9 in the study guide develops the same argument.

See also Passage 12. Coercivity means energy is large enough to control the size of a field. An adjoint moves an operation between the two sides of an integrated pairing. The pairing takes an inner product at each point and adds it over the space. The fiber identity acts at a single point. Its consequences for allowed test fields give the symmetric integrated form used for both inverses.

**What the passage is doing** The local estimates first improve the primitive and then its derivatives. The equation can subsequently be differentiated to obtain smoothness in space. Shrink the test ball and watch its volume. Can the total squared error fall to zero even if its average stays constant?

**In ordinary language** Regularity describes how many derivatives exist and how smoothly they vary. A difference quotient divides a small change in a function by the step that produced it. Uniform control of such quotients can give control of the derivative in the limit.

Having a solution in an integral sense is only a start. On a small ball, compare the varying rule for its derivatives with one whose coefficients stay fixed. Solve the simpler problem with the same boundary values. The energy of the difference is small because the coefficients change little on a small ball. On smaller balls the simpler solution varies less. Repeat at successively smaller sizes. The average change in the gradient now decays fast enough to yield a continuous derivative. The argument improves again once that first gain is available.

The size of the ball alone can make an integral small. To detect real improvement, divide by the volume and look at the typical variation that remains. If that variation decays fast enough, successive averages converge to values that vary continuously with the center. This explains the powers in the estimate.

**Evidence status** Analytic. Energy, elliptic regularity, and the geometric identities each contribute to the conclusion. The uniqueness argument uses the fixed trial in the common point tube.

**Do not accidentally conclude** Convergence in an integral norm gives no automatic derivative bound. Taking smaller steps helps only when the constants remain controlled.

**Try it** In seven flat coordinates a ball has volume proportional to $r^7$. If the integrated squared variation is bounded by a constant times $r^8$, how does its root mean square scale?

Answer: Divide by volume to get a bound proportional to $r$. Taking the square root gives $r^{1/2}$. Passing from averages to points also needs the nested ball argument.

### P43. Keep the solution smooth as the size varies

**Where we are** Section 7, manuscript lines 671-672. Lesson 9 in the study guide develops the same argument.

See also Passage 42. Regularity describes how many derivatives exist and how smoothly they vary. A difference quotient divides a small change in a function by the step that produced it. Uniform control of such quotients can give control of the derivative in the limit. The local estimates first improve the primitive and then its derivatives. The equation can subsequently be differentiated to obtain smoothness in space.

**What the passage is doing** The parameter argument gives smooth local branches through switches and endpoints. It uses the actual prescribed family of fields, with the estimates already in force. Draw two straight lines meeting at one point with different slopes. Which extra fact makes the branches in this proof agree near the join?

**In ordinary language** An implicit function solves an equation for one variable as a function of another. The local theorem used here needs a smooth equation and an invertible linear response in the variable being solved for.

If the field changes with size, the allowed directions for its correction can also change. To compare nearby equations, identify those directions with a fixed set first. At the starting size this identification is the identity. It stays invertible nearby. The positive energy leaves room for the small nonlinear change to the linear response. The local theorem now gives a smooth answer for nearby sizes. Uniqueness in the common point tube identifies that answer with the one already found. The same reasoning works near an endpoint, where a local formula can extend a little farther.

A small change of a positive energy can leave it positive. The proof measures the change relative to the original energy, so the argument applies to tests of every size. This is more useful than a fixed error allowance, which might overwhelm the energy of a sufficiently small test.

**Evidence status** Analytic. Energy, elliptic regularity, and the geometric identities each contribute to the conclusion. The uniqueness argument uses the fixed trial in the common point tube.

**Do not accidentally conclude** Matching endpoint values alone could leave a corner. Extending a formula locally does not certify all estimates on a longer interval.

**Try it** Two functions $x$ and $-x$ agree at zero. Would joining them there establish a smooth family?

Answer: No. Their slopes are one and negative one. The paper instead identifies both nearby solutions with the same smooth local function, which also identifies all derivatives.

### P44. Return to the geometric equation

**Where we are** Section 7, manuscript lines 674-691. Lesson 9 in the study guide develops the same argument.

See also Passage 10. Cohomology groups closed forms together when their difference is exact. Closed means the exterior derivative vanishes. A harmonic form has both its exterior derivative and the corresponding adjoint derivative equal to zero. The proof establishes simple connectivity and eliminates invariant harmonic two-forms. It also counts the full space of real three-dimensional period coordinates.

**What the passage is doing** The argument uses closedness, the point tube, and the two eigenvalues on two-forms. Full holonomy also uses simple connectivity and the compact holonomy criterion. Suppose the norm of a gauge error is at most a fixed fraction of itself. What nonnegative value can obey that inequality?

**In ordinary language** Gauge removal shows that the extra term used to solve a restricted equation actually vanishes. A coclosed form has zero adjoint derivative. For the final positive form this test uses the metric made by that form itself.

The equation solved so far checks only part of the possible error. Split the error into two perpendicular pieces. A variation of volume controls one by a small multiple of the other. An integral identity relates the corresponding parts of the extra gauge term. Pair these facts with the solved equation. They force a nonnegative square to be at most a small fraction of itself. It must vanish. Both pieces of the error then disappear. Closedness and the remaining geometric equation give the parallel form. The topology of this compact space supplies the last step for holonomy.

The last use of topology is worth separating. A field preserved around every loop limits how much a frame can rotate. It does not say that every allowed rotation actually occurs. The compactness and simple connectivity of this particular filled space let the proof invoke a stronger geometric result.

**Evidence status** Analytic. Energy, elliptic regularity, and the geometric identities each contribute to the conclusion. The uniqueness argument uses the fixed trial in the common point tube.

**Do not accidentally conclude** A projected solution by itself leaves an unchecked component. Preservation under transport alone yields containment of the holonomy group.

**Try it** For $0\le\sigma<1/2000$ show that $\sigma/(\sqrt2(\sqrt3-\sigma))$ is less than one.

Answer: The denominator is greater than one because $\sqrt3-\sigma>1$ and $\sqrt2>1$. The numerator is less than one. For this ratio $c$, the gauge estimate has the form $0\le X\le cX$. It forces $X=0$.

## How to check the computation

### P45. What can be reconstructed from saved coefficients?

**Where we are** Section 8, manuscript lines 693-712. Lesson 10 in the study guide develops the same argument.

See also Passage 33. A dyadic midpoint is a center value represented by an integer times a power of two. A residual measures the error left when a proposed solution is put into its equation. The midpoint and its uncertainty play different roles. The formula for the trial uses the real part of a weighted sum over the stated shifts. An additional shift controls error outside that sum.

**What the passage is doing** The residual argument applies to finite candidates under the stated mesh and execution assumptions. A fresh stored candidate and a historical temporary value have separate provenance. Imagine discarding every coefficient after recording a sum. Could you determine the sum of the squares from that one number?

**In ordinary language** A witness is a particular candidate that lets a reader test an inequality. It need not be the original candidate if the proof accepts any finite candidate meeting the full error test. Both calculations must use the one being tested.

Suppose someone writes down the sum of a list and discards the list itself. Even an exact sum tells you very little about the original entries. A later list can still serve if it comes with a full check using every entry in the right place. The paper separates the earlier totals from calculations that save the coefficients. It matters when the program saves them. An array reused for the next problem no longer describes the previous one. The record also needs enough labels to recover the correct block and time.

A reader can ask whether the candidate solver is needed a second time. With the coefficients available, the reader can reconstruct the proposed field and check both uses directly. The argument still needs the correct interpretation of each stored number, the numerical error rules, and the geometric estimates behind those rules. The short check reads a supplied set of numbers. A source build produces new ones. Both systems used one physical machine.

**Evidence status** Scope. This describes what follows from the stated evidence and where its use stops.

**Do not accidentally conclude** Repeating a total cannot recover bits that were never retained. Saving a candidate does not replace evaluating its error on the full domain.

**Try it** Can two lists with the same sum give different sums of squares? Test $(1,3)$ and $(2,2)$.

Answer: Both lists add to four. Their sums of squares are ten and eight. Equal printed totals would therefore leave a real ambiguity about the underlying data.

### P46. What the computer verifies

**Where we are** Section 8, manuscript lines 714-715. Lesson 10 in the study guide develops the same argument.

See also Passage 48. A cover of the range contains every allowed value somewhere. A partition into consecutive closed pieces may count the shared endpoints on both sides. It should have positive widths, equal adjoining endpoints, and the prescribed first and last endpoints. The rational endpoints and subdivision rules cover the scale interval. The physical chord cutoff moves with the scale throughout each piece. All the new subintervals have positive length.

**What the passage is doing** The argument depends on correct integer and floating-point operations, mesh conventions, and synchronization. A saved upper endpoint does not record every intermediate operation. Put the printed upper bound beside its unrounded value. In which direction must rounding go if strict comparisons use the printed value?

**In ordinary language** Directed rounding chooses a nearby representable value on a specified side of a calculation. An enclosure is an interval known to contain the true value. A formal proof checks a precise statement from the inputs and hypotheses written into it.

Consider a sheet of prices with an upper total. Exact arithmetic can check each sum on that sheet. You must still know that every item is present and each price belongs to the right item. For the paper the items include whole ranges of sizes, physical measurements, and errors outside finite calculations. The proofs explain why they are valid to use together. Programs compute and compare their bounds. A separate formal calculation checks the supplied numerical inequalities. Repeating those comparisons alone cannot show that a field in the geometric equation supplied the right input.

A repeated calculation can share a mistake with its first run. For example, if both runs use the wrong unit of length, their numbers may agree exactly. Checking the physical formula against the input at the point where the bound is used is a different test from checking repeatability.

**Evidence status** Scope. This describes what follows from the stated evidence and where its use stops.

**Do not accidentally conclude** A rounded estimate is useful only in the required direction. An exact arithmetic proof on supplied constants cannot detect every wrong source field.

**Try it** An upper result of $0.10004$ is printed to three decimal places. Which printed endpoint is safe for an upper comparison?

Answer: Use $0.101$. Nearest rounding gives $0.100$, which is below the original value. Even a tiny downward change could alter a strict decision.

### P47. What the distance estimate licenses

**Where we are** Section 9, manuscript lines 717-729. Lesson 10 in the study guide develops the same argument.

See also Passage 2. A background is the explicit starting field at the chosen size. A metric tells you how to measure lengths and angles. Each allowed starting or corrected form in the paper determines its own metric, so changing the field can change distances. Earlier existence results motivate a sharper question about a specified range. A previous answer at one size can use a different starting field.

**What the passage is doing** The conclusion combines the period coordinate and metric comparison. The available software and earlier single-size calculations have different roles in that conclusion. The paper also describes automated assistance with writing, derivations, and review. Those roles do not replace mathematical evidence. Pick two points and estimate their distance in the explicit geometry. What further information gives both a lower and an upper bound in the solution?

**In ordinary language** Scope means the precise range of objects and conclusions covered by an argument. A uniform estimate has one ceiling for all members of that range. The least possible ceiling could still be smaller.

Return to a pair of points on the marked space. A prescribed period tells you which starting geometry to use. A distance measured there gives a lower and an upper bound for the distance in the final geometry. The same factor applies to a different pair of points, and to a different admitted size. No single example needs to reach that factor. The statement is useful even without knowing the worst actual change. Extending it farther would need the estimates to work on an additional range of sizes, including any new changes of formula.

Two nearby scale labels may refer to quite different questions. One may ask whether a solution exists there at all. Another asks whether this particular recipe stays within a fixed error budget. A failure of the budget would leave the first question open. Success gives a solution within the specified range.

**Evidence status** Scope. This describes what follows from the stated evidence and where its use stops.

**Do not accidentally conclude** The largest certified size need not be an obstruction to further existence. Local uniqueness does not classify every representative of a class.

**Try it** Write a two-sided distance bound for a background distance $d$ with common distortion factor $c$.

Answer: The final distance lies between $d/c$ and $cd$. Indeed $d\le c\,d_{\rm final}$ gives the lower bound. The other direction gives the upper bound.

### P48. Follow every closed interval in order

**Where we are** Appendix A, manuscript lines 731-738. Lesson 10 in the study guide develops the same argument.

See also Passage 41. A seam is a shared endpoint of adjacent closed parameter intervals. A point tube is the region where the combined change stays below a fixed threshold at every point. It can contain several smaller regions used for separate estimates. The weak energy test gives uniqueness throughout the common point tube for a fixed prescribed trial. The same starting iteration also agrees at shared endpoints.

**What the passage is doing** The rational endpoints and subdivision rules cover the scale interval. The physical chord cutoff moves with the scale throughout each piece. All the new subintervals have positive length. Write the consecutive closed intervals in order. Which equality detects a gap, and what extra proof identifies the solutions at that equality?

**In ordinary language** A cover of the range contains every allowed value somewhere. A partition into consecutive closed pieces may count the shared endpoints on both sides. It should have positive widths, equal adjoining endpoints, and the prescribed first and last endpoints.

Write down each new group boundary from left to right. For those groups split into equal pieces, divide the width by the number of pieces. Mark the extra cuts in the group just before the last one. Both fall strictly within the same old piece. Check that the first new part starts where the old piece began and that the last ends where it ended. Compare the two internal joins as exact fractions. For a chosen size, find the first upper endpoint that reaches it. The preceding endpoint cannot be above that size.

There are two kinds of overlap to distinguish. A single shared endpoint helps join solutions. A whole extra copy of an interval could accidentally count a contribution twice in an integral. The parameter cover here makes a statement at each scale. It does not add costs over the different scales.

**Evidence status** Analytic. The reported comparisons rely on faithful execution. An exact computation with recorded upper bounds checks a narrower claim than the derivation of those bounds.

**Do not accidentally conclude** The number of pieces differs from the number of original charts. Numerical coverage alone cannot prove that the solutions coincide at a shared endpoint.

**Try it** One chart is subdivided into three consecutive closed parts of positive length. Starting from $68$ charts, how many pieces and internal joins are there?

Answer: Removing one and adding three gives $70$. A chain of $70$ pieces has $69$ internal joins. Both outer endpoints still belong to the chain.
