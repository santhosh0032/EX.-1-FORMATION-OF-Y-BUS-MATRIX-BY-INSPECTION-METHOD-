# EX.-1-FORMATION-OF-Y-BUS-MATRIX-BY-INSPECTION-METHOD-
 
# AIM:  
To develop a program to obtain bus admittance matrix for the given power 
system network by inspection method.

# SOFTWARE REQUIRED:
MATLAB Software
  
# THEORY: 
Bus admittance matrix is often used in power system studies. In most of the 
power system studies, it is necessary to form [Y-bus] matrix of the system by considering 
certain power system parameters depending upon the type of analysis. 
   
  For example, in the load flow analysis it is necessary to form [Y-bus] matrix 
without taking into account the generator impedance, transformer impedance must be taken 
into account in addition to the line data. 
 
  In stability analysis, line data, the generator transient reactance, transformer 
impedances and equivalent load impedance are taken into account. 
 
  Y-bus may be formed by inspection method only if there is no mutual 
coupling between the lines. Every transmission line will be represented by П equivalent. 
Shunt admittance are added to the diagonal elements corresponding to the buses at which 
they are connected. The off-diagonal elements are unaffected. The equivalent circuit of tap 
changing transformer may be considered in forming [Y-bus] matrix. 
 
  The dimensions of the [Y-bus] matrix (nxn), where n is the number of buses. 
In a power network, each bus is connected on to a few other buses. So the [Y-bus] of a large 
network is highly sparse. This property is not evident in small systems, but in systems with 
hundreds of buses, the sparsity is high. It may be as high as 99%. Hence, by applying sparsity 
technique, numerical computation time as well as computer storage requirement may be 
drastically reduced. 
 
# ALGORITHM: 
1. Initialize [Y-bus] matrix, i.e., replace all entries by zero.  
Yij = -Yji = off diagonal element. 
2. Compute Yii =  
=
n
j
ij
Y
1
 = Diagonal element.

# PROGRAM: 
Formation of Y-bus using Inspection method: 
```
clc;
clear;

% --- Y-BUS FORMATION USING INSPECTION METHOD
n = input('Enter number of buses: ');
m = input('Enter number of transmission lines:');

% Initialize
y = zeros(n,n); % Admittance between buses
b = zeros(n,n); % Line charging admittance
for k = 1:m
fprintf("n --- Line %d --- \n", k);
i = input('From bus:');
j = input('To bus:');
z = input('Enter line impedance (Z):');
yline = 1/z; % Convert impedance to admittance
bsh = input('Enter total line charging admittance:');

% Mutual admittance
y(i,j) = yline;
y(j,i) =yline;
% Line charging admittance
b(i,j) = bsh;
b(j,i) = bsh;
end

% Initialize Ybus
Ybus = zeros(n,n);
% Form Ybus using Inspection Method
for i = 1:n
for j=1:n
if i == j

% Diagonal elements
for k = 1:n
Ybus(i,i)=Ybus(i,i)+y(i,k)+b(i,k)/2;
end
else
    
% Off-diagonal elements
if y(i,j) ~= 0
Ybus(i,j) =- y(i,j);
end
end
end
end

% Display Ybus
disp('------------------------------------------------'); 
disp('Y-Bus Matrix (in per unit):');
disp(Ybus);
disp('------------------------------------------------');
```
# OUTPUT:
<img width="826" height="798" alt="image" src="https://github.com/user-attachments/assets/3ab6082f-1d8f-435e-9c53-f4fde247ee98" />

# RESULT:
Thus,To develop a program to obtain bus admittance matrix for the given power system network by inspection method is done in matlab successfully and the output is obtained.
