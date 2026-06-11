1 MOTOR CALCULATIONS
TRAY MOVEMENT MOTOR CALCULATIONS
Mass of moving tray and folding mechanism (m) = 800 g = 0.8 kg
Acceleration due to gravity (g) = 9.81 m/s²
Force required,F = m \times gF = 0.8 \times 9.81F = 7.85N
Radius of roller,r = 1cm = 0.01m
Torque required,T = F rT = 7.85 * 0.01T = 0.0785N-mT = 78.5N-mm
Factor of Safety (F.O.S) = 1.5
Total Torque,T_{total} = T \times F.O.ST_{total} = 78.5 \times 1.5T_{total} = 117.75N-mmT_{total} \approx 118N-mm
THEREFORE:-
THE MOTOR SELECTED IS A 12V DC GEARED MOTOR (60 RPM) WHICH PRODUCES APPROXIMATELY 500 N-mm TORQUE AND HAS A CURRENT RATING OF 300 mA.
SINCE,500N-mm > 118N-mm
THE SELECTED MOTOR IS SUITABLE FOR THE FOLD-O-MATIC MECHANISM.
2 ADAPTER CALCULATIONS
ADAPTER SELECTION
Current required by DC Motor 1 = 0.3A
Current required by DC Motor 2 = 0.3A
Current required by ESP32 = 0.2A
Total Current,
I = I_1 + I_2 + I_3I = 0.3 + 0.3 + 0.2I = 0.8A
Including safety margin,
I_{required} \approx 1.5A
Voltage required = 12V
THEREFORE:-
A 12V, 2A DC ADAPTER IS SELECTED TO SAFELY OPERATE THE COMPLETE SYSTEM.
