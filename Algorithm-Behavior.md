To see how the algorithm works, we need to chose some variable. 

First, we define the dataset we used for the fitness function, in this case we used the following one: 

    x = np.arange(10)
    y = x + 300 #creem la recta que volem aproximar

After that, we create an empty list called population and appended all the individuals, we chose random genotypes to started with a random population. 

    #ho comprovem generant una poblacio de 10 individus 
    for i in range(1000): 
        g1 = random.randint(1, 10)
        g2 = random.randint(1, 10)
        individu = individual(n=2, g=[g1, g2])
        poblacio.append(individu) # Añadimos a la población los individuos que vamos creando


Finally, we call the function and print the best individu after 100 generations: 
- we chose 80 new childs to generated and a 120 for the selection function of the population 

     bestindividual = algorisme(poblacio, 80, 120, x, y) 

     print(bestindividual.genotype)

To conclude, at the end of all the code will appear a genotype composed for two genes that in theory represent the best individual selected based on his fitness. 
