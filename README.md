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
clear;
clc;
clear;
z=3*(1-x)^2
endfunction a=0;
b=1;
EX=intg(a,b,f);
z=3*(1-y)^2
endfunction
EY=intg(a,b,c);
disp(EX,"i)Mean of X =")
disp(EY," Mean of Y =")
Variance
function X=g(x),
z=3*(1-x)^2,
endfunction a=0;
b=1;
EX2=intg(a,b,g)
z=3*(1-y)^2
endfunction
 EY2=intg(a,b,h);
vX2=EX2-(EX)^2;
 vY2=EY2-(EY)^2;
disp(vX2,"ii)Variance of X");
disp(vY2," Variance of Y");

Cross Correlation

x= input("type in the reference sequence=");
y= input("type in the second sequence=");
n1=max(size(y))-1;
n2=max(size(x))-1;
r=corr(x,y,n1);
plot2d3('gnn',r);
```
OUTPUT GRAPH:


<img width="758" height="604" alt="image" src="https://github.com/user-attachments/assets/888644ed-91af-4322-a337-82027a6c3305" />


OUTPUT:


<img width="526" height="483" alt="image" src="https://github.com/user-attachments/assets/c1359235-3989-48eb-a3c8-c666c9d429a4" />


TABULATION:


![WhatsApp Image 2025-10-21 at 18 46 43_109303b8](https://github.com/user-attachments/assets/05237150-50fe-41e9-b8ff-1a4127b3a461)


CALCULATION:
![WhatsApp Image 2025-10-21 at 18 49 14_a52329f5](https://github.com/user-attachments/assets/0de8d07b-d3ab-4b95-b737-c5ea7d57c8fa)

![WhatsApp Image 2025-10-21 at 18 49 16_fcd20fb0](https://github.com/user-attachments/assets/de48b56c-a125-4bdf-b8c8-b77018f78afa)

![WhatsApp Image 2025-10-21 at 18 49 18_4824acaa](https://github.com/user-attachments/assets/836471fe-2278-4504-9998-c810a05da7c8)




RESULT:
Thus the mean , variance and cross correlation are executed in Scilab and output is verified.



