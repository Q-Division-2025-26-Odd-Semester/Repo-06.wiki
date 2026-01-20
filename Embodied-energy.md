

# Embodied Energy Analysis

## 1. Formulae Used

### Motor Embodied Energy
$$E_{motor} = m \times EE_{material}$$

**Where:**
* **$m$**: mass of the motor (in kg)
* **$EE_{material}$**: embodied energy of the motor material (in MJ/kg)

> This formula estimates the total energy consumed during the manufacturing of the motor.

### Battery Embodied Energy
$$E_{battery} = \text{Capacity (kWh)} \times EE_{battery}$$

**Where:**
* **Battery Capacity** = $V \times Ah$
* **$EE_{battery}$**: Typical embodied energy of Li-ion batteries (150–250 kWh per kWh)

### Total Embodied Energy
$$E_{total} = E_{motor} + E_{battery}$$

---

## 2. Embodied Energy Calculations
*(Consumables specification as per BOM)*

### DC Gear Motor
| Parameter | Value |
| :--- | :--- |
| Rated Voltage | 12 V |
| Speed | 30 RPM |
| Mass | 0.8 kg |
| EE Coefficient | 70 MJ/kg |

**Calculation:**
$$E_{motor} = 0.8 \times 70 = \mathbf{56\ MJ}$$

### Battery (Li-ion)
| Parameter | Value |
| :--- | :--- |
| Specification | 12 V, 2 Ah |
| Capacity (Wh) | $12 \times 2 = 24\ \text{Wh}$ |
| Capacity (kWh)| $0.024\ \text{kWh}$ |

**Calculation:**
* **Energy in kWh:** $0.024 \times 200 = 4.8\ \text{kWh}$
* **Conversion to MJ:** $4.8 \times 3.6 = \mathbf{17.3\ MJ}$

---

## Final Result

> [!IMPORTANT]
> ### Total Embodied Energy
> $$E_{total} = 56 + 17.3 = \mathbf{73.3\ MJ}$$
>
> The total energy invested in manufacturing both the motor and the battery is **73.3 MJ**.