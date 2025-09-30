# MLP Function Approximation 🎯

## About the Project

In this project, I used **Multi-Layer Perceptrons (MLPs)** to approximate a few one-dimensional functions.  
The idea was to start with something simple (like a straight line) and move toward more complex functions (like a trigonometric function).  
Then, I repeated the same process but with **noisy data** to see how well the network can handle it.

---

## Part 1: Function Approximation without Noise

**Task:**  
Train an MLP to approximate three functions with different levels of complexity:

- Linear
- Nonlinear
- Trigonometric

**What I did:**

- Wrote helper functions for each step (data generation, train/test split, training, evaluation, visualization).
- Realized that one single MLP doesn’t work for all functions:
  - A complex model overfits the simple linear function.
  - A simple model underfits the trigonometric one.
- Tuned parameters like epochs, number of points, input range, layers, neurons, and activations until I got good results.

**Challenges:**

- Linear was easy.
- Nonlinear and trigonometric sometimes **overfit**.
- With lots of trial and error, I finally got decent accuracy for each function.

---

## Part 2: Function Approximation with Noise

**Task:**  
Repeat the same experiments, but this time add random noise to the data (with different standard deviations).

**What I did:**

- Used the same functions as before, just added noise before training.
- Re-trained the models on noisy datasets.

**Challenges:**

- Sometimes the models looked great on clean train/test data, but with noisy inputs, accuracy dropped by up to **10%**!
- Realized the models were memorizing patterns instead of learning the function.
- By adjusting layers and neurons, I managed to make the models more robust against noise.

---

## Requirements

```bash
pip install numpy matplotlib scikit-learn torch
```
