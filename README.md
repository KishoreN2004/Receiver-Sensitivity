# Receiver-Sensitivity
# Optical Receiver Sensitivity Analysis
# 212223065001
# Kishore N
## Objective
Determine the sensitivity of a PIN photodiode-based optical receiver by calculating the minimum received power necessary to achieve a given Q factor. Compare simulation results with those obtained analytically.
---
## Theory
If only thermal noise is considered, the sensitivity of a PIN photodiode-based receiver is:
<img width="1126" height="718" alt="image" src="https://github.com/user-attachments/assets/22298a91-302d-41e4-b254-86c9b8ec704e" />

---
## Calculations
Receiver specifications:

| Parameter                        | Value                          |
|----------------------------------|--------------------------------|
| Operating bit rate               | 2.5 Gb/s                       |
| Bandwidth                        | 1.65 × bit rate                |
| Thermal noise spectral density    | X.Y × 10⁻²² A²/Hz              |
| Desired Q factor                 | 6                              |
| PIN photodiode responsivity      | 1 A/W                          |

> **Note:** X and Y are the last two digits of your student ID.  
> Example: If ID ends with **43**, then ST = 4.3 × 10⁻²² A²/Hz.  

Using the formulas above, calculate the receiver sensitivity.

---
## Layout
The simulation layout consists of:
1. CW laser source  
2. NRZ modulator  
3. Optical attenuator  
4. PIN photodiode with electrical filter  

Settings:
- Responsivity = 1 A/W (default)  
- Dark current = 0  
- ASE noise = off  
- Thermal noise parameter = editable  

Power meters are placed:
- At the modulator output  
- After the attenuator (input to receiver)  

---

## Simulation
<img width="1920" height="1080" alt="Screenshot 2026-11-30 090337" src="https://github.com/user-attachments/assets/149d9f3d-d9ae-44ae-a5f0-eb3cba250332" />

## Report
<img width="792" height="1280" alt="image" src="https://github.com/user-attachments/assets/77d115f0-521e-4ed8-ac05-78b965846ac4" />

## Result
The analytical receiver sensitivity was calculated using the thermal noise formula based on the student ID parameters and compared directly with the OptiSystem simulation. The simulation verified this value by adjusting the optical attenuator until a target Q-factor of 6 (BER=10 −9 ) was achieved, demonstrating precise alignment between theoretical equations and simulated model performance.

