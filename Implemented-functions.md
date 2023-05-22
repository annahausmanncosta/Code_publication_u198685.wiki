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

**2. The mutation function:** This function represents the gaussian mutation. Each parameter has its own standard deviation that self-adapts during evolution. For each individual, the mutation of each parameter $i, i = 1,...n$, consists of two steps: mutation of $\sigma_i$ and mutation of parameter $x_i$ according to the new $\sigma_i$.
    
  
