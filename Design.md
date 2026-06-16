# 32-bit Floating Point Adder Using System Verilog
```systemverilog
`timescale 1ns / 1ps

module adder_comb(
    
    output logic [31:0] c,
    input logic [31:0] a,
    input logic [31:0] b
);
logic [7:0] expon_g;
logic [7:0] expon_l;
logic [23:0] mant_g;
logic [23:0] mant_l;
logic [7:0] expon_sum_pre;
logic [7:0] expon_sum_post_1;
logic [7:0] expon_sum_post_2;
logic [24:0] mant_sum_pre;
logic [23:0] mant_sum_post;
logic sign_sum;
logic sign_unequal;
logic [12:0] layer_1;
logic [6:0]  layer_2;
logic [3:0]  layer_3;
logic [1:0]  layer_4;
logic [4:0]  position [0:5];
logic [24:0] inter_mantissa;

always_comb begin
    mant_g = (a[30:0] > b[30:0])?{(|a[30:23]),a[22:0]}:{(|b[30:23]),b[22:0]};
    mant_l = (a[30:0] > b[30:0])?{(|b[30:23]),b[22:0]}:{(|a[30:23]),a[22:0]};
    expon_g = (a[30:0] > b[30:0])? a[30:23]: b[30:23];
    expon_l = (a[30:0] > b[30:0])? b[30:23]: a[30:23];
    sign_sum = (a[30:0] > b[30:0])? a[31]: b[31];
    sign_unequal = a[31] ^ b[31];
    if (sign_unequal) mant_sum_pre = mant_g - (mant_l >> (expon_g - (|expon_g) - expon_l + (|expon_l)));
    else mant_sum_pre = mant_g + (mant_l >> (expon_g - (|expon_g) - expon_l + (|expon_l)));
    expon_sum_pre = expon_g;
    position[0] = 24;
    if (mant_sum_pre[24:12]) begin
        layer_1 = mant_sum_pre[24:12];
        position[1] = position[0];
    end else begin
        layer_1 = {mant_sum_pre[11:0],1'b0};
        position[1] = position[0] - 13;
    end
    if (layer_1[12:6]) begin
        layer_2 = layer_1[12:6];
        position[2] = position[1];
    end else begin
        layer_2 = {layer_1[5:0],1'b0};
        position[2] = position[1] - 7;
    end
    if (layer_2[6:3]) begin
        layer_3 = layer_2[6:3];
        position[3] = position[2];
    end else begin
        layer_3 = {layer_2[2:0],1'b0};
        position[3] = position[2] - 4;
    end
    if (layer_3[3:2]) begin
        layer_4 = layer_3[3:2];
        position[4] = position[3];
    end else begin
        layer_4 = layer_3[1:0];
        position[4] = position[3] - 2;
    end
    if (layer_4[1]) position[5] = position[4];
    else position[5] = position[4] - 1;
    if (expon_sum_pre < 24 - position[5]) inter_mantissa = mant_sum_pre << expon_sum_pre;
    else inter_mantissa = mant_sum_pre << (24 - position[5]);
    if (expon_sum_pre < 24 - position[5]) expon_sum_post_1 = 0;
    else expon_sum_post_1 = expon_sum_pre - 24 + position[5];
    mant_sum_post = inter_mantissa[24:1] + inter_mantissa[0];
    if (!mant_sum_post) expon_sum_post_1 = 0;
    expon_sum_post_2 = expon_sum_post_1 + mant_sum_post[23];
    c = {sign_sum, expon_sum_post_2, mant_sum_post[22:0]};
end

endmodule
```

# IEEE-754 Single Precision Floating Point Adder (Combinational)

## Module Description

The `adder_comb` module implements a **32-bit IEEE-754 Single Precision Floating Point Adder/Subtractor** using purely combinational logic.

The design performs:

1. Extraction of sign, exponent, and mantissa.
2. Identification of the operand with the larger magnitude.
3. Exponent alignment.
4. Mantissa addition/subtraction.
5. Leading-one detection and normalization.
6. Exponent adjustment.
7. Rounding.
8. IEEE-754 result generation.

---

# Module Declaration

```systemverilog
module adder_comb(
    output logic [31:0] c,
    input logic [31:0] a,
    input logic [31:0] b
);
```

### Inputs

| Signal | Width | Description                    |
| ------ | ----- | ------------------------------ |
| a      | 32    | IEEE-754 Floating Point Number |
| b      | 32    | IEEE-754 Floating Point Number |

### Output

| Signal | Width | Description                    |
| ------ | ----- | ------------------------------ |
| c      | 32    | Floating Point Addition Result |

---

# Internal Signals

```systemverilog
logic [7:0] expon_g;
logic [7:0] expon_l;
```

Stores:

* `expon_g` → exponent of larger operand
* `expon_l` → exponent of smaller operand

---

```systemverilog
logic [23:0] mant_g;
logic [23:0] mant_l;
```

Stores:

* `mant_g` → mantissa of larger operand
* `mant_l` → mantissa of smaller operand

Includes hidden bit.

---

```systemverilog
logic [7:0] expon_sum_pre;
logic [7:0] expon_sum_post_1;
logic [7:0] expon_sum_post_2;
```

Exponent values before and after normalization.

---

```systemverilog
logic [24:0] mant_sum_pre;
logic [23:0] mant_sum_post;
```

Stores mantissa result:

* Before normalization
* After normalization

---

```systemverilog
logic sign_sum;
logic sign_unequal;
```

Stores:

* Final result sign
* Whether operand signs differ

---

```systemverilog
logic [12:0] layer_1;
logic [6:0]  layer_2;
logic [3:0]  layer_3;
logic [1:0]  layer_4;
```

Intermediate stages of Leading-One Detector (LOD).

---

```systemverilog
logic [4:0] position [0:5];
```

Stores detected position of the leading '1'.

---

```systemverilog
logic [24:0] inter_mantissa;
```

Intermediate normalized mantissa.

---

# Main Combinational Block

```systemverilog
always_comb begin
```

Entire floating-point addition is implemented combinationally.

---

# Step 1: Select Larger Operand

```systemverilog
mant_g = (a[30:0] > b[30:0]) ?
         {(|a[30:23]),a[22:0]} :
         {(|b[30:23]),b[22:0]};
```

### Explanation

Compares magnitudes of `a` and `b`.

The larger operand becomes `mant_g`.

Hidden bit generation:

```text
Exponent ≠ 0 → Hidden bit = 1
Exponent = 0 → Hidden bit = 0
```

Example:

```text
1.101010
```

becomes

```text
1101010
```

---

```systemverilog
mant_l = (a[30:0] > b[30:0]) ?
         {(|b[30:23]),b[22:0]} :
         {(|a[30:23]),a[22:0]};
```

Stores mantissa of smaller operand.

---

```systemverilog
expon_g = (a[30:0] > b[30:0]) ?
          a[30:23] :
          b[30:23];
```

Stores exponent of larger operand.

---

```systemverilog
expon_l = (a[30:0] > b[30:0]) ?
          b[30:23] :
          a[30:23];
```

Stores exponent of smaller operand.

---

```systemverilog
sign_sum = (a[30:0] > b[30:0]) ?
           a[31] :
           b[31];
```

Result sign is taken from larger magnitude operand.

---

# Step 2: Check Sign Difference

```systemverilog
sign_unequal = a[31] ^ b[31];
```

### Cases

| a Sign | b Sign | XOR |
| ------ | ------ | --- |
| 0      | 0      | 0   |
| 1      | 1      | 0   |
| 0      | 1      | 1   |
| 1      | 0      | 1   |

If XOR = 1 → subtraction

If XOR = 0 → addition

---

# Step 3: Align Mantissas

Exponent difference:

```systemverilog
(expon_g - (|expon_g) - expon_l + (|expon_l))
```

Equivalent to:

```text
Actual Exponent Difference
```

while accounting for denormal numbers.

---

# Step 4: Add/Subtract Mantissas

### Different Signs

```systemverilog
if (sign_unequal)
    mant_sum_pre =
    mant_g -
    (mant_l >>
    (expon_g - (|expon_g) - expon_l + (|expon_l)));
```

Performs subtraction.

---

### Same Signs

```systemverilog
else
    mant_sum_pre =
    mant_g +
    (mant_l >>
    (expon_g - (|expon_g) - expon_l + (|expon_l)));
```

Performs addition.

---

```systemverilog
expon_sum_pre = expon_g;
```

Initially keeps exponent of larger operand.

---

# Step 5: Leading-One Detection (LOD)

Purpose:

Find location of highest set bit after addition/subtraction.

This determines normalization shift amount.

---

## Layer 1

```systemverilog
position[0] = 24;
```

Maximum possible position.

---

```systemverilog
if (mant_sum_pre[24:12])
```

Checks upper 13 bits.

---

### Upper Half Contains 1

```systemverilog
layer_1 = mant_sum_pre[24:12];
position[1] = position[0];
```

No adjustment.

---

### Upper Half Empty

```systemverilog
layer_1 = {mant_sum_pre[11:0],1'b0};
position[1] = position[0] - 13;
```

Shift left and reduce position.

---

## Layer 2

```systemverilog
if (layer_1[12:6])
```

Checks upper 7 bits.

---

```systemverilog
layer_2 = layer_1[12:6];
position[2] = position[1];
```

Leading one exists.

---

Else:

```systemverilog
layer_2 = {layer_1[5:0],1'b0};
position[2] = position[1] - 7;
```

Move to lower section.

---

## Layer 3

```systemverilog
if (layer_2[6:3])
```

Checks upper 4 bits.

---

Else:

```systemverilog
position[3] = position[2] - 4;
```

Updates location.

---

## Layer 4

```systemverilog
if (layer_3[3:2])
```

Checks upper 2 bits.

---

Else:

```systemverilog
position[4] = position[3] - 2;
```

Updates location.

---

## Final Layer

```systemverilog
if (layer_4[1])
    position[5] = position[4];
else
    position[5] = position[4] - 1;
```

Determines exact leading-one position.

---

# Step 6: Normalize Mantissa

```systemverilog
if (expon_sum_pre < 24 - position[5])
```

Checks whether exponent can support required left shift.

---

### Denormal Result

```systemverilog
inter_mantissa =
mant_sum_pre <<
expon_sum_pre;
```

Shift limited by exponent.

---

### Normal Result

```systemverilog
inter_mantissa =
mant_sum_pre <<
(24 - position[5]);
```

Normalize leading one to bit 23.

---

# Step 7: Update Exponent

### Underflow

```systemverilog
if (expon_sum_pre < 24 - position[5])
    expon_sum_post_1 = 0;
```

Result becomes denormal.

---

### Normal Case

```systemverilog
else
    expon_sum_post_1 =
    expon_sum_pre -
    24 +
    position[5];
```

Adjust exponent according to normalization shift.

---

# Step 8: Rounding

```systemverilog
mant_sum_post =
inter_mantissa[24:1] +
inter_mantissa[0];
```

Round-to-nearest using LSB.

If discarded bit = 1

```text
Add 1
```

Else

```text
Keep same value
```

---

# Step 9: Handle Zero Result

```systemverilog
if (!mant_sum_post)
    expon_sum_post_1 = 0;
```

If mantissa becomes zero:

```text
Result = 0
Exponent = 0
```

---

# Step 10: Handle Mantissa Overflow

```systemverilog
expon_sum_post_2 =
expon_sum_post_1 +
mant_sum_post[23];
```

If rounding generates carry:

```text
1.xxxxx → 10.xxxxx
```

Exponent is incremented.

---

# Step 11: Generate IEEE-754 Output

```systemverilog
c = {
      sign_sum,
      expon_sum_post_2,
      mant_sum_post[22:0]
    };
```

Output format:

```text
31          23          0
+-----------+-----------+
| Sign | Exp | Fraction |
+-----------+-----------+
```

Result is packed back into IEEE-754 single precision format.

---

# Overall Data Flow

```text
Input A,B
    │
    ▼
Extract Sign/Exponent/Mantissa
    │
    ▼
Select Larger Operand
    │
    ▼
Align Smaller Mantissa
    │
    ▼
Add/Subtract Mantissas
    │
    ▼
Leading One Detection
    │
    ▼
Normalize Mantissa
    │
    ▼
Adjust Exponent
    │
    ▼
Round Result
    │
    ▼
Pack IEEE-754 Result
    │
    ▼
Output C
```

---

# Features

| Feature                   | Supported |
| ------------------------- | --------- |
| Single Precision IEEE-754 | Yes       |
| Hidden Bit Generation     | Yes       |
| Exponent Alignment        | Yes       |
| Addition                  | Yes       |
| Subtraction               | Yes       |
| Leading-One Detection     | Yes       |
| Normalization             | Yes       |
| Rounding                  | Yes       |
| Denormal Handling         | Yes       |
| Fully Combinational       | Yes       |

This design implements a complete combinational IEEE-754 floating-point adder/subtractor with normalization and rounding support.

