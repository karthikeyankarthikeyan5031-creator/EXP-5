# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |KARTHIKEYAN R | **Reg. No.:** |26018965 |
|---|---|---|---|
| **Date:** 04.12.2026| | **Batch / Section:** |26ODJ084 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation
<img width="900" height="1600" alt="WhatsApp Image 2026-11-30 at 10 08 01 PM (2)" src="https://github.com/user-attachments/assets/70c655ea-12ee-4a88-9726-db96bcdef61f" />


*[ Insert the line regulation circuit diagram here ]*

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation
<img width="900" height="1600" alt="WhatsApp Image 2026-11-30 at 10 08 02 PM" src="https://github.com/user-attachments/assets/c50b6fbd-3176-4d5d-98e1-3a83915f2925" />


*[ Insert the load regulation circuit diagram here ]*

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation
<img width="616" height="315" alt="722119930-ef5a7b09-e9a6-42cf-9ecb-b47e55e9fe0e" src="https://github.com/user-attachments/assets/ee41f27b-4389-4632-adb8-22482c088b13" />


*[ Paste the Proteus line regulation simulation screenshot here ]*

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation
<img width="602" height="322" alt="722119978-0d3aad6c-365e-4686-a5a6-631064586112" src="https://github.com/user-attachments/assets/acedd395-d5a6-4f9b-b638-3dc446e7b5d3" />


*[ Paste the Proteus load regulation simulation screenshot here ]*

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = ________ Ω, constant)
<img width="900" height="1600" alt="WhatsApp Image 2026-11-30 at 10 08 02 PM (1)" src="https://github.com/user-attachments/assets/6fc9e13c-bf4b-4243-86fe-b8e6cd1a650f" />


| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |

### B. Load regulation (Vin = ________ V, constant; VNL = ________ V)
<img width="900" height="1600" alt="WhatsApp Image 2026-11-30 at 10 08 02 PM (2)" src="https://github.com/user-attachments/assets/8ea4a3cc-b169-43a1-bc00-9ff947fbf180" />


| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)
<img width="602" height="785" alt="image" src="https://github.com/user-attachments/assets/72589ecf-94a8-4447-a696-920bf603f649" />

*[ Paste / draw the line regulation graph here ]*

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)
<img width="795" height="788" alt="image" src="https://github.com/user-attachments/assets/d9413132-4497-4017-b50a-8665453d69e4" />

*[ Paste / draw the load regulation graph here ]*

**Figure 6:** Load regulation characteristics

## RESULT
Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.

