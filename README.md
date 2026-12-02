# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:*DARUN GOPPI G * | | **Reg. No.:*26018292 * | |
|---|---|---|---|
| **Date:** | | **Batch / Section:*BE-CSE * | |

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

<img width="1280" height="960" alt="ex-5_1" src="https://github.com/user-attachments/assets/8d701df4-3f44-42d9-bdea-765cb6f5bdfe" />



**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1280" height="952" alt="ex-5_2" src="https://github.com/user-attachments/assets/de7f8676-8990-4e8b-a50c-4b20d511bfa4" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1021" height="390" alt="PROTIUS-1" src="https://github.com/user-attachments/assets/09d01af2-2df1-43b3-8faf-11a081a42803" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1006" height="370" alt="PROTIUS-2" src="https://github.com/user-attachments/assets/044c9c63-ebb3-4cb6-91b4-aa5932895071" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation 

<img width="1411" height="1115" alt="Neat Blue-Ink Voltage Tabulation Table" src="https://github.com/user-attachments/assets/3193e532-e0ac-432c-8046-0530bd64802a" />

### B. Load regulation 

<img width="1442" height="1091" alt="Handwritten Load Resistance Table-2" src="https://github.com/user-attachments/assets/4e7bbe97-575a-41b1-831f-3ec619a8cd28" />

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1280" height="936" alt="ex-5_3" src="https://github.com/user-attachments/assets/fc0fc768-9e6f-4016-8f4e-b7e304b60f7f" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1280" height="953" alt="ex-5_4" src="https://github.com/user-attachments/assets/afbc5d2b-2e77-4875-a0ca-d79a197e6a17" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
