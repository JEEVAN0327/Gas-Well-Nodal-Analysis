# Well Performance Analysis and Production Optimization Using Nodal Analysis and Python

## Overview

This project presents a Python-based nodal analysis framework for evaluating gas-well production performance by integrating the Inflow Performance Relationship (IPR) with the Tubing Performance Relationship (TPR).

The project investigates the interaction between reservoir deliverability and tubing performance to estimate the operating point of a gas well. It also compares different tubing-size configurations to understand their influence on production performance.

Using numerical interpolation and graphical analysis, the project demonstrates how Python can support petroleum production-engineering evaluations and well-performance studies.

---

## Problem Statement

Gas-well production depends on both the reservoir's ability to deliver gas and the production system's ability to transport it to the surface.

Pressure losses throughout the production system can restrict the achievable production rate. Therefore, identifying the operating point and evaluating tubing performance are important aspects of production engineering.

This project applies nodal analysis to compare reservoir inflow performance with tubing outflow performance and estimate the operating production rate under different tubing configurations.

---

## Project Objectives

- Understand the fundamentals of gas-well nodal analysis.
- Visualise Inflow Performance Relationship (IPR) and Tubing Performance Relationship (TPR) curves.
- Estimate operating points using numerical interpolation.
- Compare different tubing-size configurations.
- Evaluate the influence of tubing size on gas production performance.
- Interpret the results from a production-engineering perspective.

---

## Technical Approach

### 1. Inflow Performance Relationship (IPR)

The IPR curve represents the relationship between gas production rate and flowing bottom-hole pressure.

In this project:
- A tabulated IPR dataset is used to represent gas-well inflow performance.
- Production rate is analysed against flowing bottom-hole pressure.
- The IPR curve represents the reservoir's ability to deliver gas.

### 2. Tubing Performance Relationship (TPR)

The TPR curve represents the pressure required to transport gas through the production tubing at different flow rates.

Three tubing-size configurations are considered:

- 1.90 inches
- 2.375 inches
- 2.875 inches

The supplied TPR datasets are used to compare tubing performance and evaluate the effect of tubing configuration on the operating production rate.

### 3. Nodal Analysis

Nodal analysis combines the IPR and TPR curves to identify the operating condition of the well.

The operating point is determined at the intersection of the two performance curves:

**IPR = TPR**

Numerical interpolation is used to estimate the intersection between adjacent tabulated data points.

The analysis provides:
- Estimated operating gas production rate.
- Corresponding flowing bottom-hole pressure.
- Comparison of operating conditions for different tubing sizes.

---

## Key Features

- Python-based gas-well nodal analysis.
- IPR and TPR curve visualisation.
- Integration of reservoir inflow and tubing outflow performance.
- Comparison of three tubing-size configurations.
- Numerical interpolation for operating-point estimation.
- Production-performance comparison.
- Engineering interpretation of calculated results.

---

## Results and Engineering Insights

The analysis estimates the following operating production rates using the supplied IPR and TPR datasets.

| Tubing Size | Estimated Operating Rate |
|---|---:|
| 1.90 inches | 4,390.5 Mscf/d |
| 2.375 inches | 4,814.6 Mscf/d |
| 2.875 inches | 5,003.7 Mscf/d |

### Key Observations

- The 2.875-inch tubing configuration gives the highest estimated operating production rate in the supplied dataset.
- Tubing configuration influences the outflow performance of the gas well.
- The IPR–TPR intersection represents the estimated operating condition.
- Numerical interpolation provides a practical method for estimating operating points between tabulated values.

**Note:** These are estimates calculated from the supplied performance curves. They are not measured field production rates or field-validated forecasts.

---

## Technology Stack

| Technology | Application |
|---|---|
| Python | Computational analysis |
| NumPy | Numerical operations |
| Pandas | Data handling |
| Matplotlib | Data visualisation |
| Jupyter Notebook | Development and execution |

---

## Project Structure

```text
Gas-Well-Nodal-Analysis/
│
├── Nodal Analysis.ipynb
├── README.md
├── Project Report.pdf
│
└── data/
    └── IPR_TPR_Data.xlsx
```

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Gas-Well-Nodal-Analysis.git
```

### 2. Navigate to the project directory

```bash
cd Gas-Well-Nodal-Analysis
```

### 3. Install the required libraries

```bash
pip install numpy pandas matplotlib jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Nodal Analysis.ipynb` and execute the notebook cells.

---

## Future Improvements

The project can be extended through:

- Integration of actual gas-well production data.
- Development of analytical and physics-based IPR and TPR models.
- Incorporation of gas PVT properties.
- Multiphase flow modelling where applicable.
- Additional tubing-size and wellhead-pressure sensitivity studies.
- Artificial-lift evaluation where technically applicable.
- Economic analysis of production optimisation.
- Interactive dashboards using Plotly or Streamlit.
- Machine-learning-based production forecasting.

---

## Conclusion

This project demonstrates the application of Python-based numerical methods to gas-well nodal analysis.

By integrating IPR and TPR performance curves, the framework estimates operating production rates and compares alternative tubing configurations. The results illustrate how nodal analysis can support production-engineering evaluation and provide a foundation for more advanced well-performance optimisation studies.

---

## Author

**DUNNA JEEVAN KUMAR**  
Petroleum Engineering  
Indian Institute of Technology (ISM), Dhanbad

