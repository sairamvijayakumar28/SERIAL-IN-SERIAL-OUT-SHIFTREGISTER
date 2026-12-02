**AIM:**

To implement  SISO Shift Register using verilog and validating their functionality using their functional tables

**SOFTWARE REQUIRED:**

Quartus prime

**THEORY**

**SISO shift Register**

A Serial-In Serial-Out shift register is a sequential logic circuit that allows data to be shifted in and out one bit at a time in a serial manner. It consists of a cascade of flip-flops connected in series, forming a chain. The input data is applied to the first flip-flop in the chain, and as the clock pulses, the data propagates through the flip-flops, ultimately appearing at the output.

The logic circuit provided below demonstrates a serial-in serial-out (SISO) shift register. It comprises four D flip-flops that are interconnected in a sequential manner. These flip-flops operate synchronously with one another, as they all receive the same clock signal.

![image](https://github.com/naavaneetha/SERIAL-IN-SERIAL-OUT-SHIFTREGISTER/assets/154305477/e81c4072-37f9-46c6-8145-566764b74c3a)

Figure 01 4 Bit SISO Register

The synchronous nature of the flip-flops ensures that the shifting of data occurs in a coordinated manner. When the clock signal rises, the input data is sampled and stored in the first flip-flop. On subsequent clock pulses, the stored data propagates through the flip-flops, moving from one flip-flop to the next.
Each D flip-flop in the circuit has a Data (D) input, a Clock (CLK) input, and an output (Q). The D input represents the data to be loaded into the flip-flop, while the CLK input is connected to the common clock signal. The output (Q) of each flip-flop is connected to the D input of the next flip-flop, forming a cascade.

**Procedure**
1. Open Quartus Prime, make a new project, and create a new Verilog file.
2. Define inputs CLK, SI, CLEAR, output SO, and a 4-bit register tmp.
3. Set CLEAR to reset tmp to 0000.
4. On each rising clock edge, shift bits left, load SI into the first bit, and send the last bit to SO.
5. Save the file, set it as the Top-Level Entity, and click Start Compilation to check for errors.
6. Open the RTL Viewer to view the 4-bit shift register diagram.
7. Open the Waveform Editor, add CLK, CLEAR, SI, and SO, and apply input signals.
8. Run the simulation and verify that SI appears at SO after 4 clock pulses.

**PROGRAM**

/* Program for flipflops and verify its truth table in quartus using Verilog programming.
*/
```
Developed by: Sairam V
RegisterNumber:212225230237
```

```
module shift_reg10(clk, sin, q);
input clk;
input sin;
output [3:0] q;
reg [3:0] q;
always @(posedge clk)
begin
q[0] <= sin;
q[1] <= q[0];
q[2] <= q[1];
q[3] <= q[2];
end
endmodule

```

**RTL LOGIC FOR SISO Shift Register**
<img width="1282" height="459" alt="image" src="https://github.com/user-attachments/assets/3c046195-7b9b-4594-a6e2-a4cf49f02dcb" />

**TIMING DIGRAMS FOR SISO Shift Register**
<img width="1530" height="541" alt="image" src="https://github.com/user-attachments/assets/9a2357c8-e0c4-4d60-a7ad-97b94dd0399e" />

## RESULTS
The 4-bit Serial-In Serial-Out (SISO) Shift Register was successfully designed and implemented using Verilog HDL in Quartus Prime. The functional behavior of the circuit was validated through simulation waveforms, confirming that data shifts sequentially through the flip-flops on every positive edge of the clock signal.
