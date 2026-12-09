# Practise questions

## Section A

1. You are given a set of samples from an MCMC code in the five dimensional space $(a_1$,.. $a_5)$. Describe how you would marginalize over $a_2$ to $a_5$ to obtain the marginalized probability distribution for $a_1$.

2. Discuss the differences in how you would approach solving a linear vs. a nonlinear equation.

3. You are solving the advection equation on a grid in $x$ with constant spacing $\Delta x$. A von Neumann stability analysis of your numerical scheme gives you the result
$$\xi = 1- \alpha(1-e^{-ik\Delta x}).$$
What values of $\alpha$ give a stable method?

4. The Euler-Cromer update for the simple harmonic oscillator is
$$v_{n+1} = v_n - h x_n$$
$$x_{n+1} = x_n + h v_{n+1}.$$
Show that this update is (i) symplectic and (ii) conserves the quantity $$x^2+v^2-hxv.$$ Explain why this is useful.

5. The Euler method is
$$y(t+h) = y(t) + h f(t,y).$$
How does the error in the step scale with $h$? You use the Euler method to integrate from $t=0$ to $t=1$. If you make $h$ two times smaller, how much would this reduce the integration error?

6. What is a Jacobian matrix? Give an example of a numerical application where you would use a Jacobian and explain why the Jacobian is needed in that case.

7. Explain the idea behind Newton's method for finding the root of a nonlinear equation.

8. Explain as carefully as you can why `0.1 == 0.10000001` in Python evaluates to `False` whereas `0.1 == 0.10000000000000001` evaluates to `True`.

9. Explain what is meant by the *condition number* of a matrix. Give an example of a situation where a matrix with large condition number could cause a problem and what you would do to fix it.

10. You are solving the diffusion equation in 2-dimensions with an implicit timestep on a 128x128 grid. How much memory would you expect this calculation to use?

## Section B

For each of the following situations, explain in as much detail as you can
how you would solve the problem. You do not need to write out any code
in your answer, but you should describe in detail the algorithm you would
use, and there should be enough detail in your answer for someone to code
up the solution. For example, where appropriate you should write out the
differencing scheme you would use, the form of any matrices involved, or
describe how you would choose the values of timestep or spatial resolution
or other parameters.

1. You need to fit a non-linear model with 5 parameters to a set of 1000 data points, and obtain an estimate for the mean of each parameter and its error bar.

2. You want to solve for the eigenmodes of a string with mass density per unit length given by an arbitrary function $\rho(x)$. The string is clamped at one end ($x=0$) and left free at the other ($x=1$).

3. You need to numerically solve Schrödinger's equation
$$-{\hbar^2\over 2m}{d^2\psi\over dx^2} + V(x)\psi(x) = E \psi(x)$$
for the potential
$$V(x) =
\begin{cases}
V_1 & x < 0, \\
V_2  & 0\leq x\leq 1 \\
V_3 & x>1,
\end{cases}
$$
where $V_1$, $V_2$ and $V_3$ are constants.

4. You need to find the volume of a unit sphere in $N$ dimensions, ie. the volume of the region where $\sum_{i=1}^N x_i^2\leq 1$, accurate to 1 part in a thousand. In your answer discuss how you could make the calculation as efficient as possible.

5. You need to calculate the second derivative $d^2f/dx^2$ of a function $f(x)$ at a particular value of $x$ and get the most accurate answer that you can.

6. You need to write a code that solves Laplace's equation $\nabla^2\phi=0$ to calculate the electric potential $\phi(\mathbf{r})$ around a capacitor made up of square parallel plates of size $L$x$L$ separated by distance $d$ with a voltage difference $V$ between the plates.

7. You need to generate a set of particle speeds randomly chosen from the Maxwell-Boltzmann distribution
$$f(v) dv = \left({m\over 2\pi k_BT}\right)^{3/2} 4\pi v^2 \exp\left(-{mv^2\over 2k_BT}\right)\ dv.$$ How would you do this using (1) a random number generator that produces uniformly distributed numbers between 0 and 1, (2) a random number generator that gives you samples from a Gaussian distribution with unit standard deviation.
