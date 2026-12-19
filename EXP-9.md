# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1177" height="1600" alt="image" src="https://github.com/user-attachments/assets/a3d2a10e-6a93-4350-a2ba-69e64aaee217" />
<img width="1600" height="1346" alt="image" src="https://github.com/user-attachments/assets/11a6d303-3005-4fe9-9694-efe467e87d2e" />

# OUTPUT GRAPH :
<img width="1531" height="1299" alt="image" src="https://github.com/user-attachments/assets/83d4dbbc-c60f-412f-b88d-5c327ee2b1f0" />

# RESULT :
The FIR filter was designed using Hanning window.
