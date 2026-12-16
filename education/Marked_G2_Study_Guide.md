# A family of torsion-free $G_2$ metrics

Study guide and workbook for Patrick Iben’s marked interval paper. Use the glossary first. Answer the questions before consulting the key.

## What the result leaves open

The period distinguishes classes in the fixed marking. Changing the marking is a different question.

Uniqueness requires the same trial and gauge, an invariant primitive, and the stated point neighborhood.

The interval need not be maximal. Local extension does not give the same numerical bounds farther away.

The arithmetic proof uses supplied constants. The geometry and the physical estimates require separate arguments.

The two operating systems used the same hardware. Their agreement alone cannot establish the mathematical estimates.

## Core mechanisms

An exact change preserves periods. Bounds on a trial and a correction give an actual solution. A common gauge and a uniqueness estimate identify solutions at every shared endpoint.

## Worked glossary

**Marking** A marking gives names to the same points, spheres, and circles as the shape changes. A three-form assigns a signed number to three directions at each point. Its integral on a closed three-dimensional piece is a period. See Passage 1.

**Background** A background is the explicit starting field at the chosen size. A metric tells you how to measure lengths and angles. Each allowed starting or corrected form in the paper determines its own metric, so changing the field can change distances. See Passage 2.

**Parallel transport** Parallel transport moves a value along a path without turning it in a moving frame that follows the metric. A chord here means a shortest path of positive length within the chosen cutoff. A seminorm can vanish on a nonzero field. See Passage 3.

**Holonomy** Holonomy is the group of changes to a frame made by transport around loops. A torsion-free form stays unchanged under transport for its own metric. The symbol $G_2$ names a group of rotations preserving the special three-form in seven dimensions. See Passage 4.

**Exact form** An exact form is the exterior derivative of another form, called its primitive. The exterior derivative measures signed change on small boundaries. Stokes' theorem says its integral over a piece equals the integral of the primitive on that piece's boundary. See Passage 5.

**Quotient** A torus is a box whose opposite faces are joined. A quotient identifies points related by a listed symmetry. A point fixed by a symmetry stays in place under that operation, even when nearby points move. See Passage 6.

### Reading a period

Suppose a sphere has three marked circles available. Which one do you need? The sign and the choice of circle matter. The three integrals below use the same sphere and the direction assigned to each circle.

First circle · $0$

Second circle · $0$

Third circle · $\pi a^2$

Only the third measurement recovers $a$. Reverse its direction and the sign changes.

**Orientation** Orientation is a choice of which ordered frames count as positive. A chart is a local coordinate system. A blade is a basic alternating product of coordinate directions or their duals. Swapping any two of its slots changes its sign. See Passage 7.

**Bolt** The bolt is the sphere put in place of the tip of the normal cone. The core is the region close to that sphere. An angular circle shrinks to a point there while the sphere itself retains positive size. See Passage 8.

**Collar** A collar is a region joining two different formulas. A cutoff is a smooth weight that goes from zero to one. When every positive order derivative vanishes at an end, the weight joins smoothly to a constant there. See Passage 9.

**Cohomology** Cohomology groups closed forms together when their difference is exact. Closed means the exterior derivative vanishes. A harmonic form has both its exterior derivative and the corresponding adjoint derivative equal to zero. See Passage 10.

**Gauge** A gauge is a rule that removes freedom in how we describe a solution. Here it restricts a two-form used to produce the last change. Type $14$ means the part perpendicular to the directions obtained by inserting a vector into the starting form. See Passage 11.

**Coercivity** Coercivity means energy is large enough to control the size of a field. An adjoint moves an operation between the two sides of an integrated pairing. The pairing takes an inner product at each point and adds it over the space. See Passage 12.

### Counting a filling

The sphere meets three tangent directions. Counting cycles and counting the periods that vary in this family answer different questions.

Filled sites · $12$

Cycles per site · $3$

New coordinates · $12\cdot 3=36$

Together with seven exterior directions this gives $43$ coordinates before symmetry restrictions.

**Spectral gap** A spectral gap here is a positive lower bound on energy divided by squared size for every nonzero allowed field. A frequency counts oscillations around a circle. Angular modes separate the different ways a field can vary around a sphere. See Passage 13.

**Distortion** Distortion bounds the factor by which lengths can change in either direction. A density gives the amount contributed per unit coordinate volume. A squared form density includes both the size of the form and the volume used to integrate it. See Passage 14.

**Hessian** The Hessian is the second derivative, which measures how the first derivative changes. Here it takes two input forms and gives a new form. A fiber means the vector space of all possible values at one point. See Passage 15.

**Positive form** A positive form here has the same algebraic shape as the standard form after an invertible change of frame. This property makes a metric available. A path of such forms can be studied through the changing lengths of vectors. See Passage 16.

**Fixed point** A fixed point is an input that the rule sends back to itself. A trial is the first explicit change. Its defect is the error left in the equation. A linear response scales in direct proportion to its source. See Passage 17.

**Compact support** Compact support here means a change vanishes beyond a bounded region. Smoothing by convolution averages nearby copies with a chosen weight. An even weight treats offsets to the left and right equally. See Passage 18.

### The gap in a ratio

Suppose an energy and a squared size can each change by a factor of at most $k^7$ in either direction, with $k\ge1$. What happens to the lower bound for their ratio?

Numerator · $\times k^{-7}$

Denominator · $\times k^7$

Guaranteed factor · $k^{-14}$

Both factors matter. Reducing the energy and enlarging the squared size are the adverse choices.

**Gram matrix** A Gram matrix lists the dot products of a collection of vectors. Diagonal entries give squared lengths. Off-diagonal entries record how far two vectors point together or against one another when expressed in the same frame. See Passage 19.

**Fourier mode** A Fourier mode is a wave with a fixed rate of repetition around a circle or torus. A phase tells where that wave starts. A taper is a smooth weight used to change from one formula to another. See Passage 20.

**Interpolation** Interpolation joins two choices by varying their weights. An affine combination uses weights with sum one. A nonlinear rule can bend the resulting path away from the straight segment joining its two outputs. See Passage 21.

**Strict margin** A strict margin is the positive difference between a limit and a guaranteed ceiling below it. A continuous quantity with a strict margin stays below the limit on some neighborhood. The argument need not give the width of that neighborhood. See Passage 22.

**Ordinary inverse** An ordinary inverse estimate covers every allowed source of bounded point size. A marked estimate uses extra information about this particular source. A differentiated inverse receives its source through a derivative of the test field in the weak equation. See Passage 23.

**Upper bound** An upper bound is a ceiling that the actual quantity cannot exceed. A strict comparison requires room below its target. In the trial table most entries use millionths, so a printed unit stands for one part in a million. See Passage 24.

### Signs in a Gram matrix

For unit vectors $u,v$, the off-diagonal entry determines whether adding them reinforces or cancels their contributions.

$\langle u,v\rangle$ · $1$

$\Vert u+v\Vert ^2$ · $4$

$\Vert u-v\Vert ^2$ · $0$

Changing $v$ to $-v$ interchanges the last two answers and leaves both individual lengths unchanged.

**Cell** A cell is a repeating region whose copies fill a larger space. A root mean square comes from integrating a square, dividing by a volume, and taking the square root. Here a fixed reference volume can replace the actual cell volume. See Passage 25.

**Trace** A trace is the value of a field on a boundary. An angular average adds over directions around a sphere while holding the position along the tube fixed. A mixed term carries both a normal and a tangent direction. See Passage 26.

**Profile** A profile is a positive test function of the radius. An annulus is the region between two spheres. Dividing a field size by a falling profile makes a value near the outer edge count more. See Passage 27.

**Envelope** An envelope gives a ceiling that may vary with position. A cumulative ceiling covers everything up to the named radius. An individual ceiling covers just one specified interval and can decrease as the radius grows. See Passage 28.

**Matrix bound** A matrix bound uses one row of coefficients for each output. Multiply every coefficient by the corresponding input bound, then add. For nonnegative coefficients, raising an input ceiling can only raise the result. See Passage 29.

**Product model** A product model treats directions along the tube and directions across it as separate parts of one space. The complete model extends the normal part outward without a cutoff. A compact space instead has finite extent. See Passage 30.

### A boundary estimate

If a field has size at most two everywhere on a sphere, the same number bounds its root mean square. Examine the reverse inference with a function equal to two on one quarter of the sphere and zero elsewhere.

Nonzero fraction · $1/4$

Mean square · $2^2/4=1$

Peak · $2$

The root mean square is one. To bound the peak from this average one needs more information about the field.

**Orbit** An orbit here is the set reached by rotating the normal direction at a fixed radius. Averaging its squared values uses total angular weight one. A mean-value estimate bounds a central value using information from a surrounding region. See Passage 31.

**Pole** A pole is a location where the heat response is observed. A panel is a finite interval of integration in heat time. In bolt units one length unit is the scale of the inserted sphere, and time scales as length squared. See Passage 32.

**Dyadic midpoint** A dyadic midpoint is a center value represented by an integer times a power of two. A residual measures the error left when a proposed solution is put into its equation. The midpoint and its uncertainty play different roles. See Passage 33.

**Tail** A tail is the part of an integral beyond a chosen cutoff. A terminal observation is a separate value used to estimate that part. The spatial exterior is what lies outside a finite list of radii, even at a fixed time. See Passage 34.

**Signed sum** A signed sum keeps the positive and negative contributions together before taking an absolute value. An integration domain is the set over which values are added. A bound on a larger domain is useful here because the final integrand is nonnegative. See Passage 35.

**Torsion bound** A torsion bound here limits the failure of the background to be parallel. It gives a bound on the rate of change in each unit direction. To bound the change over a short path, multiply that rate by a length. See Passage 36.

### Time spent on the last pole

For each component the observation times are $12.5$, $50$, $200$ and $800$ in bolt units. Every pair of consecutive times bounds one interval of integration.

First width · $50-12.5=37.5$

Second width · $200-50=150$

Third width · $800-200=600$

These widths add to $787.5$. The separate observation at $800$ helps estimate the remaining tail.

**Taylor remainder** A Taylor remainder measures what a linear approximation misses. A multiplier here bounds how much that remainder changes for a small change in its input. Torsion measures a failure of the starting geometry to preserve its form under transport. See Passage 37.

**Invariant set** An invariant set for an update is a set the update sends into itself. A radius is an allowed upper bound on a norm. A Lipschitz bound limits the ratio of output separation to input separation for every pair of inputs. See Passage 38.

**Weighted norm** A weighted norm can give one measurement extra weight. Here take the larger of the physical norm and a fixed multiple of the cell norm. A contraction reduces every pairwise distance by a common factor strictly below one. See Passage 39.

**Closure** The closure of a set contains every limit reached by a convergent sequence from it. A complete space contains the limits of all sequences whose terms eventually get arbitrarily close to one another. A fixed point of an update stays put. See Passage 40.

**Seam** A seam is a shared endpoint of adjacent closed parameter intervals. A point tube is the region where the combined change stays below a fixed threshold at every point. It can contain several smaller regions used for separate estimates. See Passage 41.

**Regularity** Regularity describes how many derivatives exist and how smoothly they vary. A difference quotient divides a small change in a function by the step that produced it. Uniform control of such quotients can give control of the derivative in the limit. See Passage 42.

### The cost of a conversion

Let $E$ denote the physical norm and $N$ the cell norm. In the final pieces the working norm is $m=\max(E,550N)$. Take two numerical examples in the same units.

$E$ · $110$

$N$ · $1/5$

$m$ · $\max(110,110)=110$

Now halve $E$ and leave $N$ unchanged. The working norm stays at $110$ even as the physical norm falls to $55$.

**Implicit function** An implicit function solves an equation for one variable as a function of another. The local theorem used here needs a smooth equation and an invertible linear response in the variable being solved for. See Passage 43.

**Gauge removal** Gauge removal shows that the extra term used to solve a restricted equation actually vanishes. A coclosed form has zero adjoint derivative. For the final positive form this test uses the metric made by that form itself. See Passage 44.

**Witness** A witness is a particular candidate that lets a reader test an inequality. It need not be the original candidate if the proof accepts any finite candidate meeting the full error test. Both calculations must use the one being tested. See Passage 45.

**Directed rounding** Directed rounding chooses a nearby representable value on a specified side of a calculation. An enclosure is an interval known to contain the true value. A formal proof checks a precise statement from the inputs and hypotheses written into it. See Passage 46.

**Scope** Scope means the precise range of objects and conclusions covered by an argument. A uniform estimate has one ceiling for all members of that range. The least possible ceiling could still be smaller. See Passage 47.

**Cover** A cover of the range contains every allowed value somewhere. A partition into consecutive closed pieces may count the shared endpoints on both sides. It should have positive widths, equal adjoining endpoints, and the prescribed first and last endpoints. See Passage 48.

### Checking the cover

Group I6 has eighteen closed pieces. I7 has sixteen. To count the shared endpoints of their union, include the point where the two groups meet.

Within I6 · $17$

Between groups · $1$

Within I7 · $15$

There are $33$ joins among $34$ pieces. A join requires both endpoint estimates and an argument that identifies the solutions.

## Lesson 1. The period fixes the scale

Abstract through Corollary 1.2, manuscript lines 46-114. Passages 1-5.

**Big idea** Can a specified integral select a seven-dimensional geometry whose distances we can estimate? A marking fixes which cycle we mean. The cycle is a sphere times a unit circle. At a positive scale $a$ its oriented period is $p=\pi a^2$. The interval runs from $1/300$ through $1/100$. An exact change in the three-form keeps this integral fixed.

$p\ \longrightarrow\ a=\sqrt{p/\pi}\ \longrightarrow\ g_a\ \longrightarrow\ g(\Phi_a)$

**Picture** Place identical arrows at the ends of a curved path. Their coordinate lists might differ simply because the coordinate axes turn. Bring the far arrow back along the path before you subtract. The same rule applies to the field of interest. A short path gives the field less room to change. The square root weight grows as the path shrinks. A smooth field with a bounded rate of change still passes this test. Its difference shrinks at least as fast as the length. A separate test measures the largest size anywhere.

**How the steps fit** The theorem uses the background metric to measure the change. Take the largest point size and add the largest transported difference weighted by $\sqrt{s/\ell}$ on every minimizing segment of length $0<\ell\le s=a/40$. The sum is at most $0.000353560282348876$. The distance factor $(1000/999)^{1/3}$ works in both directions throughout the interval.

**Pitfall** The classes lie on a line in $a^2$. The metrics need not. Each of two length factors can change by $c=(1000/999)^{1/3}$, so the corrected area lies between $p/c^2$ and $c^2p$.

**Self-check** Halve the length once more. How much larger is the weight than for a full path?

**Answer** At $\ell=s/8$ the multiplier is $\sqrt{s/(s/8)}=\sqrt8=2\sqrt2$. A change of $q$ on that path therefore contributes $2\sqrt2\,q$ to the comparison.

**What you can now check** For $p=\pi/40000$, the scale is $1/200$ and the longest test path has length $1/8000$. Halving that path multiplies the weight by $\sqrt 2$.

**Diagram** Halving the path multiplies the weight by $\sqrt2$. A quarter-length path carries twice the weight.

## Lesson 2. How to replace a singular torus

Section 2, manuscript lines 116-203. Passages 6-10.

**Big idea** Start with seven directions that repeat after one unit. Three reflections with specified shifts preserve the flat form. Near a fixed torus the four transverse coordinates are identified with their simultaneous negatives. A smooth Eguchi--Hanson piece replaces the tip by a sphere. Keep the tangent circles and name the spheres consistently as $a$ varies.

$3\cdot16\ \text{lifted tori}\ \longrightarrow\ 12\ \text{filled sites}\ \longrightarrow\ 7+12\cdot3=43$

**Picture** Use a reference radius to label points and a physical radius to measure where the current formula applies. Right next to the sphere, the fourth power of each radius minus the fourth power of its own starting size stays the same. Far away the radii agree. Between these regions a smooth weight joins the two rules. The derivative estimate makes sure the order of the radii never reverses. At the sphere a raw radial coordinate can mislead. Two smooth local coordinate systems instead cover the whole sphere and show that the identification extends there.

**How the steps fit** The inner geometry meets a periodic exterior through a collar. A smooth weight is constant to every order at its edges. The removed singular term returns in the radial formula at the outer edge. The topology calculation kills all loops after filling, and removes harmonic two-forms in the invariant part. It leaves $43$ real degree-three coordinates before imposing the extra symmetry.

**Pitfall** The quotient and the later invariance condition do different jobs. The marked circle still has period one.

**Self-check** Which coefficient should multiply the exterior formula in the blue part of the drawing?

**Answer** Zero. The inner formula has weight one there. Across the collar the two weights add to one, and on the outer side the exterior weight is one.

**What you can now check** A sphere contributes three choices of tangent circle. Twelve sites therefore supply $36$ coordinates in addition to the seven bulk coordinates.

**Diagram** A radial slice through a filling. The weight stays constant on either side so the inner and outer formulas meet smoothly.

## Lesson 3. An equation with positive energy

Section 3, manuscript lines 205-284. Passages 11-16.

**Big idea** The corrected field is $\Phi=\phi+U+\mathrm d\eta$. The first change $U$ is exact and prescribed. The unknown primitive $\eta$ is an invariant two-form restricted by a gauge. The weak equation pairs fields against tests and uses the energy $Q$. The small negative term in this energy must be paid for in the lower bound.

$\eta\ \longrightarrow\ \mathrm d\eta\ \longrightarrow\ \Phi,\qquad Q(u,u)\ge\lambda\|u\|_2^2$

**Picture** Think of the energy as a bill made of two squares and one deduction. The first two measure changes of a field. The deduction comes from a defect in the starting shape. If the positive terms always dominate the deduction by enough, a field with zero energy has to vanish. To see which squares occur, apply the special algebra of the starting form to a test in the allowed directions. Its two derivative expressions are related. The coefficients in the linear equation and the extra gauge term then give the required positive sum.

**How the steps fit** Nonconstant waves around a half-period circle cost energy. Separate angular, radial, and exterior comparisons cover the other possibilities. Carry both neighboring differential estimates to the physical metric. These give $Q(u,u)\ge\lambda\|u\|_2^2$ with $\lambda>87$. A separate matrix argument controls the Hessian of the dual map by $39/25$ and gives a third derivative bound of $15$ in the required neighborhood.

**Pitfall** The energy controls a weak solution. The point and path bounds take more work.

**Self-check** Read the dots at the start and halfway along each row. Which waves can repeat after half a turn? Why do we still need another estimate?

**Answer** The constant and the two-cycle wave repeat. The one-cycle wave changes sign. Differentiation along the circle detects the two-cycle wave but gives zero on the constant, so the energy argument must treat that component separately.

**What you can now check** Try a constant wave in the circle estimate. It costs zero, so the positive energy estimate requires a separate argument for that wave.

**Diagram** A half-period shift preserves the second wave. Both oscillations cost energy, while a constant costs nothing.

## Lesson 4. The first response and the radial trial

Section 3 through Section 4, manuscript lines 286-316. Passages 17-19.

**Big idea** A linear solve gives $Y$, the first response to the projected defect of the trial. The update subtracts a second solve acting on the change of the nonlinear remainder. At the initial zero correction the remainder difference vanishes. A fixed point solves the equation with the gauge still present.

$h\ \longmapsto\ Y-\mathrm d\mathcal T\omega(h),\qquad\omega(0)=0$

**Picture** Draw a tent with straight sides. Its corners would make derivatives difficult to use. Shift the tent by small amounts and take a smooth weighted average. Integrate the result from the current radius outward and divide by the total. Before the tent starts the fraction is one. Past its last point it is zero. This gives a smooth way to pass from the required central formula to the flat one. Where tubes meet away from their centers the changes add. Close to any one sphere the other changes have already stopped.

**How the steps fit** The compact trial smooths a tent function and uses its weighted integral to change the radial formula. This matches the core, then stops at a finite outer radius. Different tubes can contribute together away from the core. Add their signed columns in a common frame before bounding their norm. The compact prescription agrees with the central field near each sphere. At an overlap, a calculation for one tube by itself is insufficient.

**Pitfall** A sign error can leave sizes unchanged while changing the equation. An integral over the full support is needed for normalization.

**Self-check** If a sign is lost in the second contribution, which check will catch it?

**Answer** Compare $5-3=2$ with $5+3=8$. The sum of the absolute values is $8$ in both cases. Checking each size separately misses the change in the signed sum.

**What you can now check** An ordinary inverse estimate prices a general load. A bound for a particular defect can also exploit the region in which it is large.

**Diagram** Two contributions along the same axis have opposite signs. Bounding each first loses six units of cancellation.

## Lesson 5. A smooth change of trial

Section 4, manuscript lines 318-351. Passages 20-22.

**Big idea** The second kind of trial retains signed waves. Each selected wave has a curved version regular at the sphere. Preserve the difference of the primitives at the join and include the other modes in the error bound. A change of taper then adjusts how the radial and exterior pieces meet.

$U_t=(1-t)U_0+tU_1,\qquad 0\le t\le1$

**Picture** Draw two dots on a curved graph. Connect the dots with a straight line. Halfway between them the line may lie well above the graph. The size of the gap depends on how sharply the graph bends. Here the curved rule takes a form to its dual. A second derivative measures the bend. The equation uses spatial changes of this rule, so the estimate also needs a third derivative. During a spatial test the weight stays fixed. It is allowed to vary with the size that labels the whole space.

**How the steps fit** A convex mixture of exact forms remains exact. The dual map is nonlinear, so the mixture of its outputs differs from the output on a mixture. A derivative estimate bounds this extra cost by $t(1-t)b_D$. On the first switch, strict estimates and smooth dependence ensure some positive width works. On the second, only the collar changes.

**Pitfall** Controlling two endpoints alone cannot control a nonlinear mixture. The first switch has no specified numerical width.

**Self-check** What fraction of the largest mixing allowance is needed at $t=1/4$?

**Answer** The coefficient is $(1/4)(3/4)=3/16$. Divide by its maximum $1/4$ to get $3/4$. The estimate must still reach the larger value halfway through the switch.

**What you can now check** At the midpoint of a trial change the mixing error costs at most $b_D/4$. Both endpoint errors can vanish while this allowance remains positive.

**Diagram** The factor $t(1-t)$ vanishes at both ends. A check of the two endpoints misses its largest value.

## Lesson 6. What the source tells the inverse

Section 5, manuscript lines 353-486. Passages 23-28.

**Big idea** The trial cost uses $w$ for the trial size, $d$ for the point defect, and $K$ for the general inverse. Each separate ceiling must hold. The sum $w+Kd$ must be strictly below $1/2000$. The largest upper sum is $0.000492532$ on the last group. The displacement column instead adds a correction radius to a trial allowance.

$\text{trial}\ \longrightarrow\ \text{defect}\ \longrightarrow\ \text{linear response}\ \longrightarrow\ \text{full update}$

**Picture** First take away one part of the solution whose size is known. The equation for what remains still has a term from the curvature of the space. That term depends on the original field. Add the known size to the length of the remainder. By the triangle rule this new quantity bounds the whole field. It can also be at most twice the known size above that field. We can now compare it with the profile. A positive peak of their ratio in the interior would give opposite signs for the same derivative test. This leaves the two edges to check.

**How the steps fit** To improve the response for this specific source, keep the location of its largest values and a bound for its integrated square. Use its own normalization in the lifted cell. The mixed derivative identity pairs two components. When a known part is removed in the annulus, keep curvature acting on the full field. Bound the rest by a positive radial profile with room for the removed part twice. Each radial ceiling must follow its own shell.

**Pitfall** The specific source estimate has extra hypotheses. It cannot replace the ordinary coefficient in the strict trial test.

**Self-check** The two examples have the same maximum. How do their root mean squares compare?

**Answer** The uniform load has root mean square $1$. The localized load has root mean square $\sqrt{1/4}=1/2$. Both still need a point allowance of one.

**What you can now check** The final group has $w+Kd=492.532$ in millionths and $T=242.9$ in the same units. Only the first calculation uses $K=52$.

**Diagram** Two loads have the same peak. The narrower one has one quarter of the squared integral on this unit interval.

## Lesson 7. Which error belongs to the integral?

Section 5, manuscript lines 488-584. Passages 29-35.

Consider a number with a known value $I=3/4$. Trial A estimates it by $5/8$ with error at most $1/8$. Trial B estimates it by $3/4$ with error at most $1/32$. Both intervals contain the true value. Taking A's estimate with B's error gives a false upper bound of $21/32$.

The radial trial in the heat calculation is a polynomial. Substituting it into the equation measures the residual. On the 39 exceptional time panels, restore the missing harmonic contribution once and round again. Both computations use this restored polynomial. Include both rounding errors.

**Try it.** If only B's error estimate is available, can we still center the interval at A?

**Answer.** Add the distance between the centers to B's error. The new radius is $(4+1)/32$, giving an upper bound of $25/32$.

At pole $6$, subtract successive times $12.5$, $50$, $200$, $800$. The three widths $37.5$, $150$, $600$ add to $787.5$. The observation at $800$ controls the tail.

For the model heat integral there are seven observation points with three components each. The finite time ranges contain $117$ panels. Short times require a separate return and local comparison. The $21$ terminal observations are used for the later tail. An omitted radial exterior must be restored to the exceptional component before combining perpendicular errors.

The nonlinear remainder enters through a derivative of the test field. The estimate must control both size and variation of the response. A local product model matches the central equation. A harmonic difference, exterior estimates, and comparisons on overlapping regions restore the compact problem. A short path crossing a dividing radius still needs a bound along its full length.

**Self-check** If only B's error is available, how much must we add for moving the center to A?

**Answer** The distance between the centers is $4/32$. Together with the error of $1/32$ this gives a safe radius of $5/32$ at A.

## Lesson 8. Why the update converges

Section 6, manuscript lines 585-638. Passages 36-39.

**Big idea** First prove the update maps the proposed set into itself. Integrate the bound for the derivative of the nonlinear remainder along the step from the trial. The late sets bound size, chord variation, and a cell norm $N=\|\cdot\|_{2,C}/\sqrt{0.0079}$. Their image uses $550H<p$ with $H$ the cell radius and $p$ the point radius.

$E_a\le m\le550E_a,\qquad 550(0.69)^{40}<1/5000$

**Picture** Draw a rectangle. Let the horizontal axis measure the greatest size at any point and the vertical axis measure the greatest weighted change. A single total could hide an excessive value along one axis. Check each coordinate of the possible output against its own side of the rectangle. In later ranges add a third direction for the cell measurement. A different calculation compares two possible inputs. If that comparison shrinks all separations by the same factor below one, repeated updates draw the inputs together. Keeping every update inside is still necessary.

**How the steps fit** Next control differences. For the last $24$ pieces use $m=\max(E_a,550N)$ on the difference. The same field must pass the cell test for the differentiated inverse. The rate in this auxiliary norm is below $0.69$. Conversion back to the original physical norm costs one factor of $550$ after forty steps.

**Pitfall** A ratio bound for each input can fail for their difference. The image and contraction tests have separate proofs.

**Self-check** Why does the rounded estimate need the fortieth step?

**Answer** With the single conversion factor, $550(0.69)^{39}>285$ millionths. At step forty it drops below $197$ millionths and therefore below $1/5000$. The test asks for a strict inequality.

**What you can now check** If $P\le150$ and $J\le64$ in millionths, the sum is at most $214$. The separate integral condition is still required.

**Diagram** All values are upper estimates in millionths. After forty steps, even the rounded rate $0.69$ gives less than $200$.

## Lesson 9. From a fixed point to a smooth family

Section 7, manuscript lines 640-691. Passages 40-44.

**Big idea** Work in the closure of the smooth allowed corrections. A contraction of an iterate gives a fixed point of the update itself by commutation. Energy uniqueness in the common point tube identifies the answers at each shared endpoint. It applies to the same prescribed trial, with the condition $P(U+\mathrm d\eta)<1/2000$.

$\text{weak solution}\ \longrightarrow\ \text{smooth branch}\ \longrightarrow\ \text{parallel form}$

**Picture** The bounds to the left of a seam can be quite different from the bounds to the right. One side might use a single radius while the other uses several. Comparing the lists is a poor way to identify solutions. Instead check that the actual trial and the equation are the same right at the join. Both candidates then lie in a common region where a much weaker measure of difference already forces equality. Once their differentials agree, the energy inequality also fixes the primitive. This argument applies at both changes of recipe.

**How the steps fit** Interior estimates give smoothness in the spatial variables. The invertible linearization then supplies a smooth solution locally in the parameter. A separate integral identity forces the extra gauge term to vanish. The resulting positive form is closed and coclosed for its own metric. The compact simply connected geometry gives full $G_2$ holonomy.

**Pitfall** Agreement of numerical ceilings says nothing about uniqueness. The common equation and point neighborhood do that work.

**Self-check** Two curves take the same value at zero. Does that give a smooth join?

**Answer** Take $y=t$ on the left and $y=2t$ on the right. The slopes disagree. In the paper both solutions lie on the same smooth local branch, which fixes their slopes as well as their values.

**What you can now check** The two branches meet at a common solution by uniqueness. Invertibility there also identifies their derivatives through a smooth local solution.

**Diagram** Both closed intervals contain the join. Agreement there requires the uniqueness argument in a common gauge.

## Lesson 10. How to check the computation

Section 8 through Appendix A, manuscript lines 693-738. Passages 45-48.

**Big idea** Start with the first lower endpoint and follow all $70$ closed pieces to the last upper endpoint. Their $69$ joins are shared. Within a group, distinguish the parameter from the physical radius and the model heat time. Check the group and the support before importing any bound. Every unit change must preserve the direction of the inequality.

$\text{field}\ \longrightarrow\ \text{enclosure}\ \longrightarrow\ \text{inequality}\ \longrightarrow\ \text{conclusion}$

**Picture** Suppose someone writes down the sum of a list and discards the list itself. Even an exact sum tells you very little about the original entries. A later list can still serve if it comes with a full check using every entry in the right place. The paper separates the earlier totals from calculations that save the coefficients. It matters when the program saves them. An array reused for the next problem no longer describes the previous one. The record also needs enough labels to recover the correct block and time.

**How the steps fit** Exact comparisons in Lean use supplied constants and rational endpoints. Geometric estimates and numerical enclosures remain separate parts of the proof. Execution relies on correct arithmetic, mesh operations, and synchronization. A repeated comparison can still share a mistaken input. The supplementary calculations let readers check the moving torsion allowance and the individual radial weights. Saved real and imaginary coefficients permit a new evaluation of both sides without running the candidate solver. This does not recover the original temporary bits.

**Pitfall** An arithmetic proof checks its own statement. It does not identify the physical field that produced a constant.

**Self-check** Can two different trials have the same signed sum? What would you check next?

**Answer** The lists $(1,-3,2)$ and $(2,-3,1)$ both sum to zero. Compare the ordered entries, shifts and mesh, then reconstruct the polynomial used in the residual estimate.

**What you can now check** To challenge a heat estimate, change one stored coefficient. A check of the signed sum and residual must use the same changed trial, including its rounding.

**Diagram** A change to one stored value changes the signed sum even when every other coefficient stays fixed.

## Worked comparisons

For $p=\pi/40000$, the scale is $1/200$ and the longest test path has length $1/8000$. Halving that path multiplies the weight by $\sqrt 2$.

A sphere contributes three choices of tangent circle. Twelve sites therefore supply $36$ coordinates in addition to the seven bulk coordinates.

Try a constant wave in the circle estimate. It costs zero, so the positive energy estimate requires a separate argument for that wave.

An ordinary inverse estimate prices a general load. A bound for a particular defect can also exploit the region in which it is large.

At the midpoint of a trial change the mixing error costs at most $b_D/4$. Both endpoint errors can vanish while this allowance remains positive.

The final group has $w+Kd=492.532$ in millionths and $T=242.9$ in the same units. Only the first calculation uses $K=52$.

At pole $6$, subtract successive times $12.5$, $50$, $200$, $800$. The three widths $37.5$, $150$, $600$ add to $787.5$. The observation at $800$ controls the tail.

If $P\le150$ and $J\le64$ in millionths, the sum is at most $214$. The separate integral condition is still required.

The two branches meet at a common solution by uniqueness. Invertibility there also identifies their derivatives through a smooth local solution.

To challenge a heat estimate, change one stored coefficient. A check of the signed sum and residual must use the same changed trial, including its rounding.

## Transfer questions

### Core ideas

1. For an oriented period $\pi/62500$, which positive scale should be used?

2. What enters the physical norm besides the largest point size?

3. Why are adjacent solutions the same on a common endpoint?

4. Which strict comparison uses the ordinary inverse? Name its three inputs.

### Boundaries

5. A trial cost equals $1/2000$. Does it pass if both separate ceilings hold?

6. Does a prescribed period establish uniqueness in all gauges?

7. Can exact arithmetic on the supplied chart constants prove the physical source estimate?

8. May we treat a terminal value at a positive time as an extra interval of integration?

### Transfer

9. A path is one ninth of the cutoff. If its raw difference is $b$, what does it contribute to the supremum?

10. A new heat calculation has four observation points, two components each, and five panels per component. Each component has one terminal observation. Count both kinds separately.

11. Two fields share a large peak. It cancels on subtraction. Can their individual cell-to-point ratios justify the late estimate for the difference?

12. If the background distance is $d$ and lengths in either metric are at most $c$ times those in the other, what range follows for the final distance?

**Teach back** Explain the central theorem in one sentence, including a limit on what it says.

## Worked answers

### Core ideas

1. Use $1/250$. Dividing by $\pi$ gives $1/62500$, and the positive square root gives the stated scale.

2. The largest difference after parallel transport in the background, weighted by $\sqrt{(a/40)/\ell}$ over every minimizing segment with $0<\ell\le a/40$, is added to it.

3. They use the same trial and gauge, and both lie in the common point tube where the energy comparison gives uniqueness.

4. It is $w+Kd<1/2000$. The inputs are the trial bound $w$, point defect bound $d$, and ordinary coefficient $K$.

### Boundaries

5. No. Equality fails the strict sum test even when the individual comparisons pass.

6. No. Uniqueness concerns a fixed trial and an invariant primitive in the specified gauge and point tube.

7. No. One must still derive the estimate for the actual field and justify its enclosure on the full domain.

8. No. The terminal test controls a later estimate. One value has no interval length and contributes no extra panel.

### Transfer

9. Its weight is three, so it contributes the candidate $3b$. Other paths may contribute more.

10. There are $4\cdot2\cdot5=40$ panels and $4\cdot2=8$ terminal observations. The observations add no integration intervals.

11. No. The difference may be spread out. Use a bound dominating both its physical norm and $550$ times its cell norm, then check the resulting load.

12. The range is $[d/c,cd]$. Compare each path both ways, then take infima.

## Teach-back rubric

1. Identify the marked period and every admitted positive scale.

2. Name the smooth torsion-free family with full holonomy.

3. Explain the size and transported change measured at the physical cutoff.

4. State one precise limit on uniqueness or on the scope of computation.

Award one point per correct response and one per criterion. Aim for at least ten correct responses, all four boundary questions, at least three transfer questions, and all four explanation points.

**Example sentence** For every $1/300\le a\le1/100$ the period $\pi a^2$ selects a smooth torsion-free member with full $G_2$ holonomy and a bound on size plus transported change up to length $a/40$, with uniqueness restricted to the prescribed gauged problem in its point tube.

### Try a shorter claim

*The two endpoint examples determine the whole interval.*

This would require an existence argument between the endpoints. The period formula tells us which scale to request. It does not solve the differential equation. The interval estimates and the agreement at shared endpoints supply that missing step.

### Try a stronger claim

*The corrected sphere has area exactly equal to the period.*

The exact correction preserves an integral of the three-form over a closed three-dimensional cycle. The sphere is two-dimensional. Its area uses two length factors, so the distance comparison supplies bounds in both directions.

### Try a different marking

*A single period classifies all metrics even after arbitrary changes of marking.*

The comparison uses a fixed cycle in one marking. A change of marking can change the cycle on which we integrate. The proof gives no classification after all such changes.

## Passage index

Passage 1. One space for many scales. Abstract, lines 46-48.

Passage 2. Choose the period first. Section 1, lines 62-72.

Passage 3. Measure both size and change. Section 1, lines 74-84.

Passage 4. What a corrected field must do. Theorem 1.1, lines 86-99.

Passage 5. A straight line of classes. Corollary 1.2, lines 101-114.

Passage 6. Count the pieces before filling. Section 2, lines 116-131.

Passage 7. Read the signs in a local frame. Section 2, lines 133-150.

Passage 8. Follow the sphere through the change of size. Section 2, lines 152-168.

Passage 9. Match the period and the two edges. Section 2, lines 170-196.

Passage 10. Which directions survive the symmetries?. Section 2, lines 198-203.

Passage 11. Choose a primitive for the correction. Section 3, lines 205-210.

Passage 12. Turn the linear equation into energy. Section 3, lines 212-227.

Passage 13. Keep the least energy positive. Section 3, lines 229-249.

Passage 14. Transfer the estimate to the real metric. Section 3, lines 251-260.

Passage 15. Control the curved part of the equation. Section 3, lines 262-266.

Passage 16. Translate a field error into a distance bound. Section 3, lines 268-284.

Passage 17. Separate the first response from the remainder. Section 3, lines 286-306.

Passage 18. Build a trial that ends at a finite radius. Section 4, lines 308-314.

Passage 19. Add the signed contributions before measuring. Section 4, lines 316-316.

Passage 20. Carry selected waves through the core. Section 4, lines 318-324.

Passage 21. How much does mixing cost?. Section 4, lines 326-335.

Passage 22. Join the two changes of prescription. Section 4, lines 337-351.

Passage 23. Three responses to three questions. Section 5, lines 353-364.

Passage 24. Read the strict trial table. Section 5, lines 366-387.

Passage 25. Recover the load in the right units. Section 5, lines 389-408.

Passage 26. Recover a mixed derivative from its partner. Section 5, lines 410-429.

Passage 27. How a boundary controls an annulus. Section 5, lines 431-467.

Passage 28. Use radial bounds where they apply. Section 5, lines 469-486.

Passage 29. Check the source before using a matrix. Section 5, lines 488-508.

Passage 30. Match the equations near a sphere. Section 5, lines 510-514.

Passage 31. Estimate all angles at one tangent point. Section 5, lines 516-538.

Passage 32. Count time panels without losing units. Section 5, lines 540-561.

Passage 33. Keep one trial for both estimates. Section 5, lines 562-572.

Passage 34. Continue past the final heat panel. Section 5, lines 574-578.

Passage 35. Where cancellation is allowed. Section 5, lines 580-584.

Passage 36. Scale the change of the starting form. Section 6, lines 585-590.

Passage 37. Integrate a changing slope. Section 6, lines 592-596.

Passage 38. Make sure the next step stays inside. Section 6, lines 598-623.

Passage 39. Use one test for an image and another for differences. Section 6, lines 625-638.

Passage 40. Pass from repeated updates to a solution. Section 7, lines 640-644.

Passage 41. Why the solutions agree at every join. Section 7, lines 646-654.

Passage 42. Get derivatives from the equation. Section 7, lines 656-669.

Passage 43. Keep the solution smooth as the size varies. Section 7, lines 671-672.

Passage 44. Return to the geometric equation. Section 7, lines 674-691.

Passage 45. What can be reconstructed from saved coefficients?. Section 8, lines 693-712.

Passage 46. What the computer verifies. Section 8, lines 714-715.

Passage 47. What the distance estimate licenses. Section 9, lines 717-729.

Passage 48. Follow every closed interval in order. Appendix A, lines 731-738.
