# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |KAVIBHARATHI C | **Reg. No.:** |26019002 |
|---|---|---|---|
| **Date:** |13-11-2026 | **Batch / Section:** |2026-AIDS |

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

<img width="1507" height="709" alt="beee 5 1" src="https://github.com/user-attachments/assets/fc60fc39-1fac-4aa6-87be-598968b35f2e" />


**Figure 1:** Zener voltage regulator – line regulation


### B. Load regulation

<img width="1440" height="625" alt="beee 5 5" src="https://github.com/user-attachments/assets/528af468-66d3-4eef-854b-239f7332a49e" />


**Figure 2:** Zener voltage regulator – load regulation

## TABULATION

### A. Line regulation 

<img width="1432" height="765" alt="beee 5 2" src="https://github.com/user-attachments/assets/3344e8b2-4f01-4f03-a058-a4e2eb2b594d" />


### B. Load regulation 

<img width="1356" height="735" alt="beee 5 6" src="https://github.com/user-attachments/assets/4b6ca0c5-d0ea-4d53-8fa7-0318afe051ed" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1308" height="744" alt="beee 5 3" src="https://github.com/user-attachments/assets/62d08690-b56b-490f-9eb4-a217e0e2cde3" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)


<img width="1513" height="807" alt="beee 5 7" src="https://github.com/user-attachments/assets/21240726-bda4-45e0-a6eb-faf724766406" />

**Figure 6:** Load regulation characteristics

## RESULT

<img width="995" height="812" alt="image" src="https://github.com/user-attachments/assets/b46a49ce-2d7e-42a1-8400-38755722b50e" />


Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
