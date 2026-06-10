# Mean-and-variance

SIMULATION OF MEAN AND VARIANCE USING SCILAB

AIM:
To write a program for mean, variance and cross correlation in SCILAB and verify the output.

EQUIPMENTS Needed

•	Computer with i3 Processor
•	SCI LAB

Algorithm
1.	Define	the	Function:	Specify the	function	you	want	to	simulate.	For	example, f(x)=sin⁡(x)f(x) = \sin(x)f(x)=sin(x) or any other function.
2.	Generate Sample Points: Decide on the range and the number of sample points. Generate these sample points within the desired range.
3.	Evaluate the Function: Compute the function values at each of these sample points.
4.	Compute Mean, Variance and Cross Correlation: Use Scilab's functions to calculate the mean and variance of the computed function values.
5.	Display Results: Output the computed mean variance and Cross Correlation

   PROCEDURE
•	Refer Algorithms and write code for the experiment.

•	Open SCILAB in System

•	Type your code in New Editor

•	Save the file

•	Execute the code

•	If any Error, correct it in code and execute again

•	Verify the generated results

PROGRAM:
```

function X=f(x) 
    z=3*(1-x)**2; 
    X=3*x*z; 
endfunction 

a=0; b=1; 
EX=intg(a,b,f); 
disp(EX,"i) Mean of X =") 


function X2=g(x) 
    z=3*(1-x)**2; 
    X2=3*x**2 *z; 
endfunction 

EX2=intg(a,b,g); 
vX=EX2-(EX)**2; 
disp(vX,"ii) Variance of X ="); 

x=[1 2 3 4 4 3 2 1]; 
n=max(size(x))-1; 

r=corr(x, n+1); 

plot2d3('gnn', r);


```
TABULATION

<img width="882" height="1626" alt="image" src="https://github.com/user-attachments/assets/89aa0876-1e6f-4439-b011-edcc33c354e4" />
<img width="1080" height="1310" alt="image" src="https://github.com/user-attachments/assets/e6211586-1441-439e-9f69-e53e552ec784" />

CALCULATION

1.Mean of X=2
 

2.Variance of x:-0.8
  

Cross correlation
Type in the reference sequence =[1 2 3 4 4 3 2 1]


OUTPUT 
<img width="1261" height="399" alt="Screenshot 2026-05-29 074702" src="https://github.com/user-attachments/assets/0b496289-e488-40f3-a4c3-15119adac3de" />
<img width="756" height="715" alt="Screenshot 2026-05-18 160843" src="https://github.com/user-attachments/assets/e40e9453-77e8-4e32-9e63-d47faeb9ae52" />

RESULT: 
Thus, the mean, variance and cross correlation are executed in Scilab and output is verified.



