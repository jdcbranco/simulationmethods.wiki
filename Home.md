Welcome to the Imperial College London simulation methods wiki!

This is our coursework for the Numerical Simulation methods class at the MSc in Mathematics and Finance (2017).

All the option classes implement the payoff function, and are organized as follows:

![Options class diagram](https://github.com/jdcbranco/simulationmethods/blob/master/diagrams/Options.png)

The main workhorse of the project is the Model class - from which the MCModel (short for Monte Carlo Model) and the Black Scholes models derive from, as follows.

![Main class diagram](https://github.com/jdcbranco/simulationmethods/blob/master/diagrams/Models.png)

In our Monte Carlo simulation, the sensitivities calculations are done on the SensitivityModel class, per Path, and are averaged inside MCModel class. The Central Differences method implementation works for any Option, but we also implemented methods that aim to reduce the variance of the sensitivities - the Pathwise differentiation and the Likelihood Ratio methods. Since those methods involve analytical closed form formulas of some degree that rely on the specific option in question, we provided only those for the (European) VanillaCall and the (Geometric Average) AsianCall

![Sensitivities class diagram](https://github.com/jdcbranco/simulationmethods/blob/master/diagrams/Sensitivities.png)

In this work we haven't implemented support for American style options - only European style options with Fixed strike.