# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1600" height="1511" alt="image" src="https://github.com/user-attachments/assets/81bf9ba6-e60f-4f93-8358-a70b4c4346f6" />
<img width="1496" height="1600" alt="image" src="https://github.com/user-attachments/assets/5ec6d20f-b83a-4c55-aa3e-2b1cb72f9871" />

# OUTPUT GRAPH :
<img width="1467" height="1560" alt="image" src="https://github.com/user-attachments/assets/dfd094b2-8f47-4aae-adda-31a509a4e6ae" />

# RESULT :
The FIR filter was designed using Rectangular window.
