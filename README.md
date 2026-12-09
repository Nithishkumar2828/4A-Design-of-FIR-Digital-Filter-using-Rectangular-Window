# FIR-FILTER-DESIGN
# EXP 4 A: Design-of-FIR-Digital-Filter-using-Rectangular-Window

# AIM 1:  To perform Design-of-LOWPASS FIR-Digital-Filter-using-Rectangular-Window using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
        clc ; 
        close ; 
        M=input('Enter the Odd Filter Length ='); 
        Wc=input('Enter the Digital Cut off frequency ='); 
        alpha= (M -1)/2 // Center Value 
        for n = 1:M 
        if (n ==alpha+1) 
        hd(n) = Wc/ %pi ; 
        else 
        hd(n) = sin(Wc *((n -1)-alpha)) /(((n -1)-alpha)*%pi); 
        end 
        end 
        // Rectangular Window 
        for n = 1:M 
        W(n) = 1; 
        end 
        //Windowing filter coefficients 
        h = hd.*W; 
        disp(h,'Filter Coefficients are') 
        [hzm,fr]= frmag (h,256) ; 
        subplot(2 ,1 ,1) 
        plot(2*fr, hzm) 
        xlabel( ' Normalized Digital Frequency w'); 
        ylabel( 'Magnitude '); 
        title( ' Frequency Response of  FIR LPF using Rectangular Window ') 
        hzm_dB = 20* log10 (hzm); 
        subplot (2 ,1 ,2); 
        plot(2*fr , hzm_dB); 
        xlabel( ' Normalized Digital Frequency W' ); 
        ylabel( 'Magnitude in dB'); 
        title('Frequency Response of FIR LPF using Rectangular Window');

# CALCULATION:
<img width="935" height="1600" alt="b0366a2c-a044-4b32-b554-d3be218f6a4b" src="https://github.com/user-attachments/assets/ad9e6616-c344-4aca-b209-d1d058c32aee" />
<img width="899" height="1599" alt="b0aa2614-a80a-4136-982b-6ba48b8ed197" src="https://github.com/user-attachments/assets/8d575c75-b5de-4d75-b194-906cbdebd9f3" />

<img width="899" height="1599" alt="52217520-9ac7-408c-9ccc-3c83597de055" src="https://github.com/user-attachments/assets/1bb6feb6-b744-436d-9d35-0d37dba96b2e" />
<img width="899" height="1599" alt="824d326e-035b-4e37-b3c3-62475480d0e7" src="https://github.com/user-attachments/assets/66323c5f-7dfa-40d4-91cd-b729e8d8290c" />




# OUTPUT: 
<img width="899" height="1599" alt="707381d0-100a-4c4b-a0d9-8e2ebcfb208a" src="https://github.com/user-attachments/assets/df45decf-4038-457a-b737-a1f663514da1" />

# RESULT: 

Thus design of low pass FIR digital filter using-Rectangular-Window waveforms were plotted and output was verified.

# AIM 2: To perform DESIGN OF HIGH PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

clc;
clear;
close;

N = 21;               
wc = %pi / 2;         
alpha = (N - 1) / 2;  

hd = zeros(1, N);
for n = 0 : N-1
    if n == alpha then
        hd(n+1) = 1 - (wc / %pi);
    else
        hd(n+1) = -sin(wc * (n - alpha)) / (%pi * (n - alpha));
    end
end

w = ones(1, N);      

h = hd .* w;         

[H, w_freq] = frmag(h, 256); 

figure;
subplot(2, 1, 1);
plot2d3(0:N-1, h);          
plot(0:N-1, h, 'ro');       
xtitle('Impulse Response', 'n', 'h(n)');
xgrid(1);

subplot(2, 1, 2);
H_dB = 20 * log10(H);       
plot(w_freq, H_dB);
xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
xgrid(1);

# OUTPUT: 
<img width="1917" height="892" alt="image" src="https://github.com/user-attachments/assets/297ecb72-b2b5-4a88-958b-ba98fa0e584f" />


# RESULT: 
Thus design of HIGH pass FIR digital filter using-Rectangular-Window waveforms were plotted and output was verified.

# AIM 3: To perform DESIGN OF BAND PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

clc;
clear;
close;

N = 21;               
wc1 = %pi / 4;        
wc2 = 3 * %pi / 4;    
alpha = (N - 1) / 2;  

hd = zeros(1, N);
for n = 0 : N-1
    if n == alpha then
        hd(n+1) = (wc2 - wc1) / %pi;
    else
        hd(n+1) = (sin(wc2 * (n - alpha)) - sin(wc1 * (n - alpha))) / (%pi * (n - alpha));
    end
end

w = ones(1, N);      

h = hd .* w;         

[H, w_freq] = frmag(h, 256); 

figure;
subplot(2, 1, 1);
plot2d3(0:N-1, h);          
plot(0:N-1, h, 'ro');       
xtitle('Impulse Response', 'n', 'h(n)');
xgrid(1);

subplot(2, 1, 2);
H_dB = 20 * log10(H);       
plot(w_freq, H_dB);
xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
xgrid(1);

# OUTPUT: 
<img width="1917" height="893" alt="image" src="https://github.com/user-attachments/assets/0633be88-a7a0-4125-b6f8-a6c93f0b745b" />


# RESULT: 
Thus design of BAND pass FIR digital filter using-Rectangular-Window waveforms were plotted and output was verified.

# AIM 4: To perform DESIGN OF BAND STOP FIR DIGITAL FILTER using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

clc;
clear;
close;

N = 21;               
wc1 = %pi / 4;        
wc2 = 3 * %pi / 4;    
alpha = (N - 1) / 2;  

hd = zeros(1, N);
for n = 0 : N-1
    if n == alpha then
        hd(n+1) = 1 - ((wc2 - wc1) / %pi);
    else
        hd(n+1) = (sin(wc1 * (n - alpha)) - sin(wc2 * (n - alpha))) / (%pi * (n - alpha));
    end
end

w = ones(1, N);      

h = hd .* w;         

[H, w_freq] = frmag(h, 256); 

figure;
subplot(2, 1, 1);
plot2d3(0:N-1, h);          
plot(0:N-1, h, 'ro');       
xtitle('Impulse Response', 'n', 'h(n)');
xgrid(1);

subplot(2, 1, 2);
H_dB = 20 * log10(H);       
plot(w_freq, H_dB);
xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');
xgrid(1);

# OUTPUT: 

<img width="1917" height="892" alt="image" src="https://github.com/user-attachments/assets/6a52e341-a44f-4758-a435-6a877a60d228" />

# RESULT: 
Thus design of BAND STOP FIR digital filter using-Rectangular-Window waveforms were plotted and output was verified.
