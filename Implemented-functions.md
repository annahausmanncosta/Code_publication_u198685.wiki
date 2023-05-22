Were you will find all the necessary functions we need to do for the implementation of the code.

**1. The assign fitness function:** This function is used to calculated the fitness of each individual based on it genotype.
We use the mean square error, and the dataset of the equation (a, b) are the correspondant genotypes. :
    
    a = individu.genotype[0]
    b = individu.genotype[1]
    x = np.arange(1, 11)       
    y = a * x + b
    ysoroll = y + np.random.normal(loc=0, scale=1, size=(10)) 
    
    MSE = np.mean(np.square(y - ysoroll))
    fitness = 1.0 / MSE


***Input of the function***: an individual, x, y

***Output of the function***: the fitness that correspond to the individual input

**2. The mutation function:** This function represents the gaussian mutation. Each parameter has its own standard deviation that self-adapts during evolution. For each individual, the mutation of each parameter $i, i = 1,...n$, consists of two steps: mutation of $\sigma_i$ and mutation of parameter $x_i$ according to the new $\sigma_i$.

- $\sigma_i(t+1)=\sigma_i(t) exp(\tau' r' + \tau \hat{r_i})$

- $x_i(t+1) = x_i(t) + \sigma_i(t+1)r_i$
    
On:
- $\tau' \propto 1 /\sqrt{2 n} $
- $\tau \propto 1/\sqrt{2 \sqrt n}$
- $r', \hat{r_1},...\hat{r_n}, r_1,...,r_n$ són i.i.d variables aleatòries extretes de la distribució normal estàndard $\mathcal{N}(0,1)$.

We can do a loop to go through all the gens. 

for i in range(n):
        
        r_prime = np.random.normal(0,1)     
        r_hat = np.random.normal(0,1)  
        r = np.random.normal(0,1) 

        fill.sigma[i] = fill.sigma[i]*math.exp(tau_prime*r_prime + tau*r_hat)
    
        fill.genotype[i] = fill.genotype[i] + fill.sigma[i]*r  


***Input of the function***: an individual

***Output of the function***: a mutate individual of the next generation

**3. Order and select function:** This two functions work together for select the best individus of the population.

In the order function, you enter the population and regarding the fitness of each individual, sort the population from best to worst fitness. On the other hand, the select function, once sorted, it selects the desired number of individuals with the best fitness.

Order function only need this line: 

    list(sorted(poblacio, key=lambda atr: atr.fitness))

Select function use a condition to return the desired population: 
   
    if mu>= len(poblacio):
        
        return (poblacio)
        
    else: 
        
        return (poblacio[-mu:])




