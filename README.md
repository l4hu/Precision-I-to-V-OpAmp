# Precision-I-to-V-OpAmp
High-performance Transimpedance Amplifier (TIA) for DAC current-to-voltage conversion with low noise and high linearity.
Assume the DAC has two differential current outputs: $I_{out+}$ and $I_{out-}$.
1. Op-Amp ($U_1$): Primary I-to-V Stage
   + Inverting Input (-): Connected directly to the $I_{out-}$ current branch of the DAC.
   + Non-inverting Input (+): Connected directly to Ground.
   + Feedback: A resistor $R_{f1}$ is connected from its own output ($V_{out1}$) back to the inverting input (-).
2. Op-Amp ($U_2$): Summing Stage
   + Inverting Input (-): This serves as a summing node for two signals:
     1. The current $I_{out+}$ from the remaining DAC branch.
     2. The output voltage $V_{out1}$ (from Op-Amp 1) via a series resistor $R_s$.
   + Non-inverting Input (+): Connected directly to Ground.
   + Feedback: A resistor $R_{f2}$ is connected from the final output back to the inverting input (-).
3. Differences between Op-Amp 1 ($U_1$) and Op-Amp 2 ($U_2$)
   Both stages operate based on the "Virtual Ground" principle at the inverting terminal to maintain the DAC's linear operation.
   | Feature                | Op-Amp (U₁)                          | Op-Amp (U₂)                              |
|-----------------------|--------------------------------------|-------------------------------------------|
| **Name**              | Transimpedance Amplifier (TIA)       | Summing Inverting Amplifier               |
| **Main Function**     | Converts current \( I_{out-} \) into voltage and inverts its phase. | Receives \( I_{out+} \) and sums it with the voltage from \( U_1 \) to create the difference \( (I_{out-} - I_{out+}) \). |
| **Input Signal**      | Receives a single current source.    | Receives a mix of a current source \( (I_{out+}) \) and a voltage source \( (V_{out1}) \). |
| **System Role**       | Acts as an intermediate buffer and creates a reference signal. | The final stage that determines the output and cancels Common-Mode Noise (CMRR). |
| **Component Requirements** | Requires a compensation capacitor \( (C_f) \) for stability due to DAC capacitance. | Requires \( R_s \) and \( R_{f2} \) to be precisely matched with \( R_{f1} \). |
+ Operating Principle
  Design assumption: All resistors are equal ($R_{f1} = R_{f2} = R_s = R$).
  Stage 1: At Op-Amp 1 ($U_1$)
  The output voltage is calculated as:
                  $$V_{out1} = -I_{out-} \cdot R$$
  Stage 2: At Op-Amp 2 ($U_2$)
  Based on the current summing rule at the virtual ground node:
                  $$V_{out} = -\left( I_{out+} \cdot R + V_{out1} \cdot \frac{R}{R} \right)$$
  Final Result
  Substituting the value of $V_{out1}$ into the equation above:
                  $$V_{out} = -(I_{out+} \cdot R - I_{out-} \cdot R)$$
                  $$V_{out} = (I_{out-} - I_{out+}) \cdot R$$
  This configuration ensures that both $I_{out+}$ and $I_{out-}$ pins of the DAC always see a $0V$ potential (Virtual Ground). This is critical for current-output DACs because if the voltage at these pins were to fluctuate, it would cause non-linearity and signal distortion.
  <img width="376" height="419" alt="image" src="https://github.com/user-attachments/assets/32459e51-3845-4e45-a0f7-1f25ca27bd0a" />


Transimpedance Amplifier (TIA) Overview

The Transimpedance Amplifier mechanism effectively eliminates the issues associated with passive resistance by leveraging the Virtual Ground concept.
1. Zero Input Impedance ($Z_{in} \approx 0$): In ideal conditions, an Op-Amp possesses an extremely high open-loop gain. Through the negative feedback loop, the Op-Amp adjusts its output voltage so that the potential at the inverting input terminal $(-)$ always equals the potential at the non-inverting terminal $(+)$. Since the $(+)$ terminal is tied to Ground ($0V$), the $(-)$ terminal is maintained at a level nearly equal to $0V$, creating a Virtual Ground.
2. Current Input Behavior:
Because the input impedance of the Op-Amp is effectively infinite, the input current ($I_{in}$) coming from the DAC cannot flow into the inverting input $(-)$ terminal.
3. Current Path through Feedback Resistor ($R_f$):
Since the current cannot enter the Op-Amp, the entire current from the DAC is "forced" to flow through the feedback resistor ($R_f$) as it moves toward the Op-Amp's output.
4. Output Voltage Generation:
According to Ohm’s Law across the feedback resistor ($R_f$), the voltage at the output is determined as follows:
                 $$V_{out} = V_{virtual\_ground} - (I_{in} \cdot R_f)$$
                 $$V_{out} = 0 - (I_{in} \cdot R_f)$$
                 $$V_{out} = -I_{in} \cdot R_f$$
                  
