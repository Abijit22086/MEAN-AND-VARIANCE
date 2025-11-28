# MEAN-AND-VARIANCE
AIM:


To write a program for mean, variance and cross correlation in SCILAB and verify the output.

EQUIPMENTS Needed:


1.Computer with i3 Processor
2.SCI LAB


Algorithm:

1.Define	the	Function:	Specify the	function	you	want	to	simulate.	For	example, f(x)=sin⁡(x)f(x) = \sin(x)f(x)=sin(x) or any other function.
2.Generate Sample Points: Decide on the range and the number of sample points. Generate these sample points within the desired range.
3.Evaluate the Function: Compute the function values at each of these sample points.
4.Compute Mean, Variance and Cross Correlation: Use Scilab's functions to calculate the mean and variance of the computed function values.
5.Display Results: Output the computed mean variance and Cross Correlation 

PROCEDURE:
1.Refer Algorithms and write code for the experiment.
2.Open SCILAB in System
3.Type your code in New Editor
4.Save the file
5.Execute the code
6.If any Error, correct it in code and execute again
7.Verify the generated results


PROGRAM
```
clc;
clear;

function fx = pdfx(x)
    z = 4*(1-x)^2;
    fx = x*z;
endfunction

a = 0;
b = 1;
EX = intg(a, b, pdfx);

function fy = pdfy(x)
    z = 8*x*(1-x);
    fy = x*z;
endfunction

EY = intg(a, b, pdfy);

disp("1)Mean of X =",EX);
disp("2)Mean of Y =",EY);

function p = f1(u)
    q = 4*(1-u)^2;
    p = u^2 * q;
endfunction

a = 0;
b = 1;

EX2 = intg(a, b, f1);

function r = f2(v)
    s = 8*v*(1-v);
    r = v^2 * s;
endfunction

EY2 = intg(a, b, f2);

vX2 = EX2 - (EX)^2;
vY2 = EY2 - (EY)^2;

disp("3) Variance of X =",vX2);
disp("4)Variance of Y =",vY2);

x= input("type in the reference sequence=");
y= input("type in the second sequence=");
S1=max(size(y))-1;
S2=max(size(x))-1;
r=corr(x,y,S1);
plot2d3('gnn',r);

```
OUTPUT GRAPH:


<img width="1001" height="788" alt="Screenshot 2025-11-27 020325" src="https://github.com/user-attachments/assets/2e1d6f54-b5b0-4406-b4f8-e232877238f8" />



OUTPUT:

<img width="610" height="566" alt="Screenshot 2025-11-27 020350" src="https://github.com/user-attachments/assets/a6f9010f-6b2b-45eb-9925-91f9f3c2205d" />


TABULATION:

<img width="996" height="1280" alt="image" src="https://github.com/user-attachments/assets/0efb0198-51e6-4b0a-9450-b4d8d84f8ded" />

CALCULATION:

<img width="824" height="1280" alt="image" src="https://github.com/user-attachments/assets/98bfb2d4-0a78-4331-a141-45f4471e9c42" />
<img width="748" height="1280" alt="image" src="https://github.com/user-attachments/assets/1446b1ce-28e3-4020-9ed9-ecbc007fc0ab" />

RESULT:
Thus the mean , variance and cross correlation are executed in Scilab and output is verified.



