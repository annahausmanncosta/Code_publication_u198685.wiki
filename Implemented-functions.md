Were you will find all the necessary functions we need to do for the implementation of the code.

**1. The assign fitness function:** This function is used to calculated the fitness of each individual based on it genotype.
We use the mean square error, and the dataset of the equation (a, b) are the correspondant genotypes. :
    
    a = individu.genotype[0]
    b = individu.genotype[1]
            
    y = a * x + b
    ysoroll = y + np.random.normal(loc=0, scale=1, size=(10)) 
    
    MSE = np.mean(np.square(y - ysoroll))
    fitness = 1.0 / MSE
    
  
