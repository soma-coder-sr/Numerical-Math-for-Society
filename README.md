# 🧮 Numerical Mathematics for Society

Welcome to my research repository. Here, I bridge the gap between **abstract mathematics** and **human survival** by solving real-world challenges using numerical simulations.

---

## 🦠 Project 1: Epidemic Projection & Hospital Resource Planning

### 📌 The Problem
During an infectious disease outbreak (e.g., COVID-19, Dengue), healthcare systems need to know when the **Infection Peak** will occur to manage hospital beds and ICU resources.

### 🧮 Mathematical Modeling (SIR Model)
I have modeled the population dynamics using a system of **Ordinary Differential Equations (ODEs)**:

$$\frac{dS}{dt} = -\frac{\beta S I}{N}$$
$$\frac{dI}{dt} = \frac{\beta S I}{N} - \gamma I$$
$$\frac{dR}{dt} = \gamma I$$

### 🛠️ Implementation Strategy
Instead of using built-in libraries, I implemented the **4th Order Runge-Kutta (RK4)** numerical method from scratch. This ensures high precision in predicting the transition between Susceptible, Infected, and Recovered states.

### 📊 Simulation Results
The following projection shows the "Infection Peak" and how the population stabilizes over 160 days:

![Epidemic Projection Plot](epidemic_plot.png)

### 🌍 Real-world Survival Impact
- **Flattening the Curve:** By simulating different $\beta$ (infection rate) values, this model helps policymakers see the impact of social distancing.
- **Healthcare Readiness:** Predicts the maximum number of active cases ($I_{max}$) to ensure no one dies due to a lack of hospital beds.

---

## 🛠️ Technical Stack
- **Languages:** Python (NumPy, Matplotlib)
- **Format:** Jupyter Notebook (.ipynb)
- **Methodology:** Numerical Analysis, ODE Solving (RK4)

## 👤 Author
**Mst. Ifat Zahan Soma** B.Sc. in Mathematics, HSTU  
*Specializing in  Machine learning,PINNs and Mathematical Modeling*
