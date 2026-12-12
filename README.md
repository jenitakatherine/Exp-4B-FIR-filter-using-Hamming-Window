# Design-of-FIR-Filters-using-Hamming-window
#          DESIGN OF FIR DIGITAL FILTERS USING HAMMING WINDOW
# AIM: 
          
  To generate design of FIR digital filters using Hamming Window using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for LPF,HPF,BPF, BSF
#LPF:
~~~

clc;
clear;
close;

// FIR LOW PASS FILTER USING HAMMING WINDOW

// USER INPUT
N = evstr(input("Enter number of samples N (odd): ", "string"));
wc_pi = evstr(input("Enter cutoff frequency (Wc/pi): ", "string"));

// VALIDATION
if modulo(N,2) == 0 | N < 3 then
    error("Enter an odd value of N greater than or equal to 3");
end

if wc_pi <= 0 | wc_pi >= 1 then
    error("Enter cutoff frequency between 0 and 1");
end

// CUTOFF FREQUENCY
Wc = wc_pi * %pi;

// SYMMETRIC SAMPLE INDEX
n = -(N-1)/2 : (N-1)/2;

// INITIALIZE
hd = zeros(1,N);

// IDEAL LOW PASS FILTER
for k = 1:N
    if n(k) == 0 then
        hd(k) = Wc/%pi;
    else
        hd(k) = sin(Wc*n(k))/(%pi*n(k));
    end
end

// HAMMING WINDOW
w = 0.54 + 0.46*cos(2*%pi*n/(N-1));

// FIR FILTER COEFFICIENTS
h = hd .* w;

// DISPLAY RESULTS
disp("Sample index n:");
disp(n);

disp("Ideal impulse response hd(n):");
disp(hd);

disp("Hamming Window w(n):");
disp(w);

disp("FIR LOW PASS FILTER COEFFICIENTS:");
disp(h);

// SYMMETRY CHECK
disp("Symmetry check:");
disp(norm(h - h($:-1:1)) < 1e-10);

// IMPULSE RESPONSE
scf(0);
subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR Low Pass Filter - Hamming Window");
xgrid();

// FREQUENCY RESPONSE
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for k = 1:M
    for m = 1:N
        H(k) = H(k) + h(m)*exp(-%i*omega(k)*n(m));
    end
end

subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("Frequency Response");
xgrid();
~~~
#HPF:
~~~

clc;
clear;
close;

// FIR HIGH PASS FILTER USING HAMMING WINDOW

// USER INPUT
N = evstr(input("Enter number of samples N (odd): ", "string"));
wc_pi = evstr(input("Enter cutoff frequency (Wc/pi): ", "string"));

// VALIDATION
if modulo(N,2) == 0 | N < 3 then
    error("Enter an odd value of N greater than or equal to 3");
end

if wc_pi <= 0 | wc_pi >= 1 then
    error("Enter cutoff frequency between 0 and 1");
end

// CUTOFF FREQUENCY
Wc = wc_pi * %pi;

// SAMPLE INDEX
n = 0:N-1;

// ALPHA
alpha = (N-1)/2;

// INITIALIZE
hd = zeros(1,N);

// IDEAL HIGH PASS FILTER
for k = 1:N

    x = n(k) - alpha;

    if x == 0 then
        hd(k) = 1 - Wc/%pi;
    else
        hd(k) = (sin(%pi*x) - sin(Wc*x))/(%pi*x);
    end

end

// HAMMING WINDOW
w = 0.54 - 0.46*cos(2*%pi*n/(N-1));

// FIR FILTER COEFFICIENTS
h = hd .* w;

// DISPLAY RESULTS
disp("Sample index:");
disp(n);

disp("Ideal impulse response:");
disp(hd);

disp("Hamming Window:");
disp(w);

disp("FIR HIGH PASS FILTER COEFFICIENTS:");
disp(h);

// SYMMETRY CHECK
disp("Symmetry check:");
disp(norm(h - h($:-1:1)) < 1e-10);

// IMPULSE RESPONSE
scf(0);

subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR High Pass Filter - Hamming Window");
xgrid();

// FREQUENCY RESPONSE
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for k = 1:M

    for m = 1:N
        H(k) = H(k) + h(m)*exp(-%i*omega(k)*n(m));
    end

end

// MAGNITUDE RESPONSE
subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR High Pass Filter Using Hamming Window");
xgrid();

~~~
#BPF:
~~~

clc;
clear;
close;

// USER INPUT
N = evstr(input("Enter number of samples N (odd): ", "string"));
wc1_pi = evstr(input("Enter lower cutoff frequency (Wc1/pi): ", "string"));
wc2_pi = evstr(input("Enter upper cutoff frequency (Wc2/pi): ", "string"));

// VALIDATION
if modulo(N,2) == 0 | N < 3 then
    error("Enter an odd value of N");
end

if wc1_pi <= 0 | wc2_pi >= 1 | wc1_pi >= wc2_pi then
    error("Enter valid cutoff frequencies");
end

// CUTOFF FREQUENCIES
Wc1 = wc1_pi * %pi;
Wc2 = wc2_pi * %pi;

// SYMMETRIC SAMPLE INDEX
n = -(N-1)/2 : (N-1)/2;

// IDEAL BAND PASS FILTER
hd = (sin(Wc2*n)-sin(Wc1*n))./(%pi*n);

// CORRECT VALUE AT n = 0
center = (N+1)/2;
hd(center) = (Wc2-Wc1)/%pi;

// HAMMING WINDOW
w = 0.54 + 0.46*cos(2*%pi*n/(N-1));

// FIR COEFFICIENTS
h = hd .* w;

// DISPLAY RESULTS
disp("Sample index:");
disp(n);

disp("Ideal impulse response:");
disp(hd);

disp("Hamming Window:");
disp(w);

disp("FIR BAND PASS FILTER COEFFICIENTS:");
disp(h);

disp("Symmetry check:");
disp(norm(h-h($:-1:1)) < 1e-10);

// IMPULSE RESPONSE
scf(0);
subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR Band Pass Filter - Hamming Window");
xgrid();

// FREQUENCY RESPONSE
M = 500;
omega = linspace(0,%pi,M);

// Vectorized frequency response
H = zeros(1,M);

for q = 1:M
    H(q) = sum(h .* exp(-%i*omega(q)*n));
end

subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR Band Pass Filter - Frequency Response");
xgrid();
~~~
#BSF:
~~~

clc;
clear;
close;

// FIR BAND STOP FILTER USING HAMMING WINDOW

// USER INPUT
N = evstr(input("Enter number of samples N (odd): ", "string"));

wc1_pi = evstr(input("Enter lower cutoff frequency (Wc1/pi): ", "string"));

wc2_pi = evstr(input("Enter upper cutoff frequency (Wc2/pi): ", "string"));

// VALIDATION
if modulo(N,2) == 0 | N < 3 then
    error("Enter an odd value of N greater than or equal to 3");
end

if wc1_pi <= 0 | wc2_pi >= 1 | wc1_pi >= wc2_pi then
    error("Enter valid cutoff frequencies");
end

// CUTOFF FREQUENCIES
Wc1 = wc1_pi * %pi;
Wc2 = wc2_pi * %pi;

// SYMMETRIC SAMPLE INDEX
n = -(N-1)/2 : (N-1)/2;

// INITIALIZE IDEAL RESPONSE
hd = zeros(1,N);

// IDEAL BAND STOP FILTER
hd = (sin(Wc1*n)-sin(Wc2*n))./(%pi*n);

// CENTER SAMPLE
center = (N+1)/2;
hd(center) = 1-(Wc2-Wc1)/%pi;

// HAMMING WINDOW
w = 0.54 + 0.46*cos(2*%pi*n/(N-1));

// FIR FILTER COEFFICIENTS
h = hd .* w;

// DISPLAY RESULTS
disp("Sample index n:");
disp(n);

disp("Ideal impulse response hd(n):");
disp(hd);

disp("Hamming Window w(n):");
disp(w);

disp("FIR BAND STOP FILTER COEFFICIENTS:");
disp(h);

// SYMMETRY CHECK
disp("Symmetry check:");
disp(norm(h-h($:-1:1)) < 1e-10);

// IMPULSE RESPONSE
scf(0);

subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR Band Stop Filter - Hamming Window");
xgrid();

// FREQUENCY RESPONSE
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

// FREQUENCY RESPONSE CALCULATION
for q = 1:M
    H(q) = sum(h .* exp(-%i*omega(q)*n));
end

// MAGNITUDE RESPONSE
subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR Band Stop Filter - Frequency Response");
xgrid();
~~~

# OUTPUT for LPF,HPF,BPF, BSF
#LPF:
<img width="1912" height="1011" alt="image" src="https://github.com/user-attachments/assets/4f41afb5-9dff-49ef-9c6b-881bdbda5cd8" />
#HPF:
<img width="1915" height="1005" alt="image" src="https://github.com/user-attachments/assets/33431def-ea1d-4f11-b0d7-6b7c637b7d77" />
#BPF:
<img width="1907" height="845" alt="image" src="https://github.com/user-attachments/assets/a6d648ed-dd4a-4e43-a404-a2f247c9eb24" />
#BSF:
<img width="1916" height="1007" alt="image" src="https://github.com/user-attachments/assets/aec8b7e0-70ce-403e-8f04-f30143571b2d" />

# RESULT
Thus, The program was run successfully for the Hamming window
