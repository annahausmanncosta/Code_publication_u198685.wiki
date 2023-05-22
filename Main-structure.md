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

**The structure of the main function:**
 
Started with the calculation of all the individual fitness, we need to call the fitness function created before: 

     for individu in poblacio:
         assign_fitness (x,y,individu)

Once the fitness of the entire population is calculated, using the mutate function, we create a new population. We create an empty list and add all the individuals created with the mutation function once we have selected the individual from the previous generation.

        for i in range (lamb): #generem lamb fills
            individu_pare = random.randint(0,len(poblacio)-1) #seleccionem un pare
            fills = mutate(poblacio[individu_pare]) #creem el fill a partir d'aquell pare + mutacio
            poblacio_fills.append(fills) #afegim els fills a una llista
            assign_fitness (x,y,fills) #calculem la fitness dels fills

Finally we put the two population together and select the best individus, this individus generate çthe new generation that will be the new input for the algorithm function. After x generation, in this case we chose 100 generation, we select the best individu for the last generation. 

        #actualizem la poblacio, que torna a entrar al bucle 100 vegades
        poblacio = seleccio_poblacio
    
    bestindividu = poblacio[0] #el primer individu de la ultima generació 



