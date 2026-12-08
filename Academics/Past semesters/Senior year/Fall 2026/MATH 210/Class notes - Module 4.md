# MATH 210 | Module 4

## **Review**

**Orthogonality**

- Finding a third orthogonal vector using the cross product

  [[Screenshot 2026-12-07 at 9.57.43 PM.png]]

**Linear dependence**

[[Screenshot 2026-12-07 at 10.06.13 PM.png]]

**Gram-Schmidt**

[[Screenshot 2026-12-07 at 10.08.23 PM.png]]

## **Chapter 9.3**

**Multi-variable functions and level curves**

- **Level curves:** curves where f(x,y) is a constant

- **Matching equations with contour maps and surface graphs**

  [[Screenshot 2026-12-08 at 2.14.17 AM.png]]

## **Chapter 9.4**

**Partial derivatives**

- When you take a partial derivative, you keep one variable fixed and find the derivative wrt the other

[[Screenshot 2026-12-08 at 2.22.29 AM (1).png]]

- For $f_y$, $x$ is fixed, and for $f_x$, $y$ is fixed


- Geometrically, $f_y$​ takes the slope of the tangent to the curve where *x* is fixed

## **Chapter 9.5**

**Gradient**

- The **gradient of a function** is two partial derivatives bundled into one new function

  [[Screenshot 2026-12-08 at 2.24.52 AM.png]]
- Note that gradients are perpendicular to the level curves and point towards higher values
  - The path of water points opposite the gradient
- **Gradient facts**

[[Screenshot 2026-12-08 at 2.25.37 AM.png]]

## **Chapter 9.6**

**Minima and maxima**

- A saddle point is a point where the gradient of $f$ is 0
- If $f$ has a local max/min at a point, and the gradient exists at that point, then the gradient is 0
- But just because the gradient is 0 at a point, there is not necessarily a local max/min there

**Steps for gradient descent**

1. Calculate the gradient at the given point 
2. Take a step in the negative gradient direction
3. Compute a new point

   [[Screenshot 2026-12-08 at 2.30.34 AM.png]]

**Note that the best fit line is usually defined by minimizing the sum of squares of the distance between the line and every point** 

## **Chapter 9.7**

**Neural networks**

- A neural network takes an input and produces an output between 0 and 1 that represents a level of certainty 
- Each neuron is connected to each neuron in the following layer
- **Perceptron**
  - Simplest type of neuron
  - Takes several binary inputs and creates a binary output
  - **The perceptron will fire if its weight is greater than the negative bias**
    - Weights are assigned to each connection and biases are assigned to each perceptron
- **Sigmoidal neuron**
  - Based on the sigmoid function
  - Takes any real number input and creates a binary output
  - Provides an architecture where small changes in weights or biases only cause small changes in outputs
- **RELU neurons**
  - Some neural networks use RELU functions instead of sigmoidal functions
    - RELU functions are easier to compute, but not differentiable everywhere
  - This is because of the reason
- Building a neural network
  - Decide on the network’s architecture
  - Find the right weights and biases (use gradient descent)
  - 