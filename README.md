## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |  | **Reg. No.:** |  |
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1280" height="1021" alt="WhatsApp Image 2026-12-02 at 7 47 56 PM" src="https://github.com/user-attachments/assets/7e954c21-67f4-4471-9236-69a9803a5d9e" />

### B. KCL circuit diagram

<img width="1280" height="1027" alt="WhatsApp Image 2026-12-02 at 7 48 20 PM" src="https://github.com/user-attachments/assets/e8dafe6d-aecf-41e0-8bb3-8209b2135276" />


## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="825" height="418" alt="image" src="https://github.com/user-attachments/assets/9e382663-ab00-4196-ac55-a4d67fd2be97" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="814" height="414" alt="image" src="https://github.com/user-attachments/assets/db5de898-06b1-4631-894e-1a3df8e76bb0" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 16.68 | 27.8 | 55.6 | 100.05 |
| Practical | 100 | 16.7| 27.8 | 55.6 | 100.1 |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | -1.58| 1.85| 0.56| 52.63| 18.8 | 23.3 |
| Practical |1.58 | 1.05 | 0.53 | 52.6 | 16.2 | 25.1 |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1071" alt="WhatsApp Image 2026-12-02 at 7 49 49 PM" src="https://github.com/user-attachments/assets/c7831cc5-9436-4fcc-8e24-342917fc8663" />
<img width="1600" height="546" alt="WhatsApp Image 2026-12-02 at 7 50 13 PM" src="https://github.com/user-attachments/assets/d9533fae-501d-4df8-88f9-3978c40ee28a" />


### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1600" height="1030" alt="WhatsApp Image 2026-12-02 at 7 50 37 PM" src="https://github.com/user-attachments/assets/3616bfe4-a61e-4565-8092-314b63681171" />
<img width="1600" height="519" alt="WhatsApp Image 2026-12-02 at 7 50 54 PM" src="https://github.com/user-attachments/assets/0065f543-be7e-4a79-8582-21b885c2741e" />


## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
