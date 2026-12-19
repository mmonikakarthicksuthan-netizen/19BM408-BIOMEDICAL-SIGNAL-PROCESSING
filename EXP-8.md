# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1331" height="1600" alt="image" src="https://github.com/user-attachments/assets/b3b53eee-77ba-4c1b-82c3-3b98526a096a" />
<img width="1408" height="1600" alt="image" src="https://github.com/user-attachments/assets/26f78c05-75d9-44d1-9cb5-89700791b368" />

# OUTPUT GRAPH :
<img width="1573" height="1321" alt="image" src="https://github.com/user-attachments/assets/87b896ad-2981-463d-96e3-75d020ef6995" />

# RESULT :
The FIR filter was designed using Hamming window .

