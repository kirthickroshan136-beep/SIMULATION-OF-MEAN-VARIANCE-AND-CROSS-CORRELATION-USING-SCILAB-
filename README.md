<img width="821" height="1280" alt="image" src="https://github.com/user-attachments/assets/da6367a1-98ee-456f-affd-6e88ed403edb" /># SIMULATION-OF-MEAN-AND-VARIANCE-USING-SCILAB

---
Aim:

To write a program for mean, variance and cross correlation in SCILAB and verify the output.

---
Apparatus Required


1.	Computer with i3 Processor
2.	SCI LAB

  ---
  
Theory

Mean and variance are two fundamental statistical parameters used to describe the characteristics of a dataset or signal. In Scilab, these parameters can be computed and simulated to analyze the behavior and spread of data, especially in signal and system analysis.

---

Algorithm

1.	Define	the	Function:	Specify the	function	you	want	to	simulate.	For	example, f(x)=sin⁡(x)f(x) = \sin(x)f(x)=sin(x) or any other function.
2.	Generate Sample Points: Decide on the range and the number of sample points. Generate these sample points within the desired range.
3.	Evaluate the Function: Compute the function values at each of these sample points.
4.	Compute Mean, Variance and Cross Correlation: Use Scilab's functions to calculate the mean and variance of the computed function values.
5.	Display Results: Output the computed mean variance and Cross Correlation 


---

Program
~~~
function X=f(x)
   z=10*(5-x)^2;
   X=x*z
endfunction
a=0;
b=1;
EX=intg(a,b,f);
function Y=c(y)
  z=10*(5-y)^2;
  Y=y*z;
endfunction
EY=intg(a,b,c); 
disp(EX,"i)Mean of X =");
disp(EY,"Mean of Y =");

function X=g(x)
    z=10*(5-x)^2;  
    X=x^2*z
endfunction
a=0;
b=1;
EX2=intg(a,b,g);
function Y=h(y)
    z=10*(5-y)^2;
    Y=y^2*z;
endfunction
EY2=intg(a,b,h);
vX2=EX2-(EX)^2;
vY2=EY2-(EY)^2;
disp(vX2,"ii)Variance of X");
disp(vY2," Variance of Y");

x= input("type in the reference sequence=");
y= input("type in the second sequence="); n1=max(size(y))-1;
n2=max(size(x))-1;
r=corr(x,y,n1);
plot2d3('gnn',r);
~~~

---

Output :

![WhatsApp Image 2025-11-04 at 22 43 01_5fa47c80](https://github.com/user-attachments/assets/7549993e-172d-49c1-90b5-99b708f83170)


<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/4390e5fb-15f4-4173-a3f3-db61d88913a9" />

---

Tabulation:

<img width="821" height="1280" alt="image" src="https://github.com/user-attachments/assets/c3ceee98-66f3-4c76-8eda-594cb92e4bae" />


Calculation:
<img width="1280" height="700" alt="image" src="https://github.com/user-attachments/assets/c8c858d6-da8f-4aff-b8af-baa5ef34de32" />
<img width="826" height="1280" alt="image" src="https://github.com/user-attachments/assets/be75d2d5-848f-4a34-8516-216931d01a37" />
<img width="1190" height="1327" alt="image" src="https://github.com/user-attachments/assets/4efaba20-d812-4e1e-a01f-e685a1fe07d6" />



---

Result

Thus the mean , variance and cross correlation are executed in Scilab and output is verified.g
