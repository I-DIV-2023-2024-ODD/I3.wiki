# MOTOR SIZING 
### i) To Calculate Torque:-<br>
As we know that, Torque(T)= F x r <br>
We need to find the Force(F)<br>
W.K.T, <br>
F= μ x m <br>
But , <br>
Total Mass(m)= m1+m2+m3+m4 <br>(m1,m2,m3,m4 are the masses of individual components )<br>
m1=0.018 kg <br>
m2=0.6 kg <br>
m3=0.215 kg<br>
m4=0.3 kg<br><br>
Therefore, <br>
F= μ x m<br>
F= 0.7 X [0.018+0.6+0.215+0.3]<br>
F= 0.7 x 0.566<br>
F=0.396 N/m<br><br>
As, <br>
T= F x r<br>
T= 0.396 x 4 <br>
T=1.584 kg/cm <br>
By multiplying   the safety factor value  to obtained  torque= 1.5 <br>
Total Torque= 1.584 x 1.5<br>
## T=2.34 kg/cm<br><br>
By comparing the torque to the rpm motor chart , we get <br>
## Motor used should be ≈ 60-100 RPM Motor <br><br>
# POWER ADAPTION CALCULATIONS<br>
|Component|Quantity|Current|Total Current|
|---------|--------|-------|-------------|
|Arduino Mega 2560|1|400mA|400mA x 1.2=0.4A|
|100 RPM DC MOTOR|3|500mA|500 x 1.2x3=1.8A|


Total current = 0.4+1.8 = 2.2A<br>
Total Current = 2.2A<br>
Therefore ,<br>
Power (P) = V x I<br>
=12V x 2.2 <br>
= 13.44W<br>
## As power is 13.44 we use 12V,2A 2 adapters


