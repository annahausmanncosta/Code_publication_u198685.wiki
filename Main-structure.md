The main structure to create the algorithm is based to the function named "algorisme"
The inputs of the function are the all inputs that the other functions need it. 

The function use the **class individual** to create all the population. The class individual has the next attributes: 
- Number of genes in the genotype
- Genotype (as a list of two elements)
- Fitness
- Sigma 
- Boundlow and Boundhigh

Also, the class has two methods: 
- Set random genotype (in the case we not define any genotype)
- Set sigma: to assign a initial sigma for all the individus before the simulation.

** The structure of the main function: **
 
Started with the calculation of all the individual fitness, we need to call the fitness function created before: 

     for individu in poblacio:
         assign_fitness (x,y,individu)
 