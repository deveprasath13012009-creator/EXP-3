## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** | | **Reg. No.:** | |
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

<img width="688" height="517" alt="Screenshot 2026-12-08 232248" src="https://github.com/user-attachments/assets/2baaa05c-e0a6-48b1-8784-acf5eb45b2ac" />


**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

 <img width="403" height="127" alt="Screenshot 2026-12-08 233025" src="https://github.com/user-attachments/assets/11500660-096a-49ca-bbd1-d19f688318bb" />


| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |

## B. CROSS CONNECTION

### Circuit diagram

<img width="690" height="512" alt="Screenshot 2026-12-08 232259" src="https://github.com/user-attachments/assets/b6f1a09d-7c1d-4a80-84b2-c0d557394e73" />


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

<img width="402" height="127" alt="Screenshot 2026-12-08 233039" src="https://github.com/user-attachments/assets/c849cab1-6e55-43c2-91e3-cbb5c1e81fd1" />

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |

## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="686" height="412" alt="Screenshot 2026-12-08 232312" src="https://github.com/user-attachments/assets/ce7d43b5-fb87-467f-9ad9-bc398f6bee9d" />

**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

<img width="686" height="365" alt="Screenshot 2026-12-08 232324" src="https://github.com/user-attachments/assets/cebebc8e-8c58-4933-a99d-61042f1bde5b" />


**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
