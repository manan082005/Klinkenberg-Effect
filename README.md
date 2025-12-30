# Klinkenberg-Effect  
k(g) = k(l) + c(1/pm)  
kg = measured gas permeability pm = mean pressure kL = equivalent liquid permeability, i.e., absolute permeability, k c = slope of the line  
c = b.k(l) = 6.9 kL^(-0.36)  
6.9kL^(0.64) + pmkL - pm*kg = 0  

## Procedure/Algorithm  

Equation 3 can be used to calculate the absolute permeability when only one gas permeability measurement (kg) of a core sample is made at pm. This nonlinear equation can be solved iteratively by using the Newton-Raphson iterative methods. The proposed solution method can be conveniently written as

k(i+1) = k(i) - f(ki)/f'(ki)

where ki = initial guess of the absolute permeability, md ki+1 = new permeability value to be used for the next iteration i = iteration level f(ki) = Equation 3 f'(ki) = first-derivative of Equation 3

f'(ki) = 4.416 ki^(-0.36) + pm
The iterative procedure is repeated until convergence is achieved when f(ki) approaches zero or when no changes in the calculated values of ki are observed.

(Courtsey- Tarek Ahmed)
