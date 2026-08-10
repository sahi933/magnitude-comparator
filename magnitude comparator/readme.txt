# 🔍 2-Bit Magnitude Comparator Using Verilog

## 📌 Project Description

This project implements a **2-bit Magnitude Comparator** using Verilog HDL.

A magnitude comparator is a combinational logic circuit used to compare two binary numbers.

The circuit determines whether:

```text
A > B
A = B
A < B
```

This project uses two 2-bit binary inputs, `A` and `B`, and produces three outputs.

---

## 🎯 Objective

The objectives of this project are:

* To understand the operation of a magnitude comparator.
* To design a 2-bit comparator using Verilog HDL.
* To create a Verilog testbench.
* To test different combinations of inputs.
* To verify the comparison results through simulation.

---

## 🔧 Inputs and Outputs

| Signal      |  Width | Description          |
| ----------- | -----: | -------------------- |
| `A`         | 2 bits | First binary number  |
| `B`         | 2 bits | Second binary number |
| `A_greater` |  1 bit | HIGH when A > B      |
| `A_equal`   |  1 bit | HIGH when A = B      |
| `A_less`    |  1 bit | HIGH when A < B      |

---

## ⚙️ Working Principle

The comparator compares the two binary inputs.

### When A is greater than B

```text
A > B → A_greater = 1
```

### When A is equal to B

```text
A = B → A_equal = 1
```

### When A is less than B

```text
A < B → A_less = 1
```

Only one of the three outputs is HIGH for valid binary inputs.

---

## 📊 Truth Table

Since `A` and `B` are 2-bit numbers, each can have four possible values.

| A  | B  | A > B | A = B | A < B |
| -- | -- | ----: | ----: | ----: |
| 00 | 00 |     0 |     1 |     0 |
| 00 | 01 |     0 |     0 |     1 |
| 00 | 10 |     0 |     0 |     1 |
| 00 | 11 |     0 |     0 |     1 |
| 01 | 00 |     1 |     0 |     0 |
| 01 | 01 |     0 |     1 |     0 |
| 01 | 10 |     0 |     0 |     1 |
| 01 | 11 |     0 |     0 |     1 |
| 10 | 00 |     1 |     0 |     0 |
| 10 | 01 |     1 |     0 |     0 |
| 10 | 10 |     0 |     1 |     0 |
| 10 | 11 |     0 |     0 |     1 |
| 11 | 00 |     1 |     0 |     0 |
| 11 | 01 |     1 |     0 |     0 |
| 11 | 10 |     1 |     0 |     0 |
| 11 | 11 |     0 |     1 |     0 |

---

## 💻 Verilog Code

```verilog
module magnitude_comparator (
    input  wire [1:0] A,
    input  wire [1:0] B,
    output reg       A_greater,
    output reg       A_equal,
    output reg       A_less
);

always @(*) begin
    A_greater = 1'b0;
    A_equal   = 1'b0;
    A_less    = 1'b0;

    if (A > B)
        A_greater = 1'b1;
    else if (A == B)
        A_equal = 1'b1;
    else
        A_less = 1'b1;
end

endmodule
```

---

## 🧪 Testbench

The testbench checks several combinations where `A` is greater than, equal to, and less than `B`.

```verilog
`timescale 1ns/1ps

module magnitude_comparator_tb;

    reg  [1:0] A;
    reg  [1:0] B;

    wire A_greater;
    wire A_equal;
    wire A_less;

    magnitude_comparator uut (
        .A(A),
        .B(B),
        .A_greater(A_greater),
        .A_equal(A_equal),
        .A_less(A_less)
    );

    initial begin

        $monitor("Time=%0t | A=%b (%d) | B=%b (%d) | A>B=%b | A=B=%b | A<B=%b",
                 $time, A, A, B, B,
                 A_greater, A_equal, A_less);

        A = 2'b00; B = 2'b00; #10;
        A = 2'b01; B = 2'b00; #10;
        A = 2'b00; B = 2'b01; #10;
        A = 2'b10; B = 2'b01; #10;
        A = 2'b01; B = 2'b10; #10;
        A = 2'b11; B = 2'b11; #10;
        A = 2'b11; B = 2'b01; #10;
        A = 2'b01; B = 2'b11; #10;

        $finish;
    end

endmodule
```

---

## 📈 Simulation Output

```text
Time=0  | A=00 (0) | B=00 (0) | A>B=0 | A=B=1 | A<B=0
Time=10 | A=01 (1) | B=00 (0) | A>B=1 | A=B=0 | A<B=0
Time=20 | A=00 (0) | B=01 (1) | A>B=0 | A=B=0 | A<B=1
Time=30 | A=10 (2) | B=01 (1) | A>B=1 | A=B=0 | A<B=0
Time=40 | A=01 (1) | B=10 (2) | A>B=0 | A=B=0 | A<B=1
Time=50 | A=11 (3) | B=11 (3) | A>B=0 | A=B=1 | A<B=0
Time=60 | A=11 (3) | B=01 (1) | A>B=1 | A=B=0 | A<B=0
Time=70 | A=01 (1) | B=11 (3) | A>B=0 | A=B=0 | A<B=1
```

---

## 🔄 Verification

Example:

```text
A = 10
B = 01
```

In decimal:

```text
A = 2
B = 1
```

Therefore:

```text
A > B = 1
A = B = 0
A < B = 0
```

Another example:

```text
A = 01
B = 11
```

Therefore:

```text
A > B = 0
A = B = 0
A < B = 1
```

The simulation confirms the expected results.

---

## 🛠️ Tools Used

* Verilog HDL
* Icarus Verilog
* ModelSim / Vivado
* GTKWave
* GitHub

---

## ▶️ How to Run Using Icarus Verilog

### Step 1: Compile

```bash
iverilog -o comparator_sim magnitude_comparator.v magnitude_comparator_tb.v
```

### Step 2: Run

```bash
vvp comparator_sim
```

The simulation results will be displayed in the terminal.

---

## 📈 Waveform

You can generate a waveform using GTKWave, ModelSim, or Vivado.

The waveform should contain:

```text
A
B
A_greater
A_equal
A_less
```

Save the waveform screenshot as:

```text
output/waveform.png
```

---

## 📁 Project Structure

```text
2-bit-magnitude-comparator-verilog/
│
├── README.md
├── magnitude_comparator.v
├── magnitude_comparator_tb.v
└── output/
    ├── simulation_output.txt
    └── waveform.png
```

---

## 🎯 Conclusion

The 2-bit Magnitude Comparator was successfully designed and verified using Verilog HDL.

The circuit correctly determines whether one binary number is greater than, equal to, or less than another binary number.

The simulation verifies all three comparison conditions:

```text
A > B
A = B
A < B
```

This project demonstrates the design and verification of a basic combinational logic circuit using Verilog HDL.
