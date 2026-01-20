# Motor Selection and Power Supply Validation: Mini Conveyor Belt

This document outlines the design parameters and torque calculations for a mini conveyor belt system.

## Project Specifications

| Parameter | Value |
| :--- | :--- |
| **Conveyor Belt Length (L)** | 30 cm |
| **Roller Diameter (D)** | 4 cm |
| **Belt Width** | 6–8 cm |
| **Motor Speed** | 30 RPM |
| **Supply Voltage** | 12V DC |

---

## Torque Calculation

### 1. Required Force ($F$)
The force required to move the load is calculated based on friction and mass:

$$F = \mu \cdot m \cdot g$$

**Parameters:**
* Friction coefficient ($\mu$): $0.3$ (Standard for belt systems)
* Mass ($m$): $1 \text{ kg}$
* Gravity ($g$): $9.8 \text{ m/s}^2$

**Calculation:**
$$F = 0.3 \cdot 1 \cdot 9.8 = 2.94 \text{ N}$$



### 2. Roller Radius ($r$)
$$r = \frac{D}{2} = \frac{0.04 \text{ m}}{2} = 0.02 \text{ m}$$

### 3. Torque ($\tau$)
$$\tau = F \cdot r$$
$$\tau = 2.94 \cdot 0.02 = 0.0588 \text{ Nm}$$

**Conversion to kg·cm:**
Using the conversion $1 \text{ Nm} = 10.2 \text{ kg}\cdot\text{cm}$:
$$\tau = 0.0588 \cdot 10.2 \approx 0.6 \text{ kg}\cdot\text{cm}$$

---

## Safety Factor (FoS)

To ensure the motor can handle real-world variations and start-up loads, a Safety Factor is applied.

* **FoS:** 3
* **Required Torque ($\tau_{req}$):**
$$\tau_{req} = 0.6 \cdot 3 = 1.8 \text{ kg}\cdot\text{cm}$$

**Final Selection Requirement:** Choose a 12V DC motor with at least **30 RPM** and a rated torque of **1.8 kg·cm** or higher.

