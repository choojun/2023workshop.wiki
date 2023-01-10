Evolutionary Computing
### Learning outcomes

Upon the hands-on completion, participant will be able
* to understand on the concept of GA in evolutionary computing
* to manipulate the GA with Octave programming

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-3.4:-Defuzzification-%5BPython%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-4.2:-Differential-Evolution-(DE)-for-multi-and-many-objectives-%5BOctave%5D)

### Requirement: Software and reading
1. Octave with its IDE, see setup details at the section [Setup Octave](https://github.com/choojun/2023workshop/wiki/0.3:-Setup-Octave)
2. Read through references as follows.
   * Wikipedia at URL https://en.wikipedia.org/wiki/Genetic_algorithm
   * MIT Open Courseware clip at URL https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-034-artificial-intelligence-fall-2010/lecture-videos/lecture-13-learning-genetic-algorithms/
   * Coursera clip at URL https://www.coursera.org/learn/functional-mri-2/lecture/O96gd/module-9-advanced-experimental-design-iii-optimizing-experimental-designs-with
   * https://www.tutorialspoint.com/genetic_algorithms



### Step 1: Open file and understand code - with x^2 function
1. Find the files genetic_algorithm_ea.m and roulette.m in the directory ec_with_octave.
2. Open these file with the Octave IDE. You should see the following lines of code.

<details>
  <summary>
    The Octave code - genetic_algorithm_ea.m.
  </summary>

```
% Optimizing f(x)=x^2 within a range [0, 63]
clear;
rand('seed',70);
crossover_prob = 0.90;
mutation_prob  = 0.05;
Max_gen        = 20;
highest_f      = 63^2;
generation     = 0;

% Track best individual and display convergence
figure(1);
Best(generation+1) = 0;
plot(Best); xlabel('Generation'); ylabel('Fitness Values');
grid on
title('Fitness Values of Each Generation');
text(0.5, 0.95, ['Last value = ', num2str(Best(generation+1))], 'Units', 'normalized');
drawnow;

% Step 1 - generate an initial population
Ch = rand(6,6)>0.5;
 
for g=1:Max_gen
    % Step 2 - evaluate fitness
    Ch_str    = num2str(Ch);
    x         = bin2dec(Ch_str);
    fitness_v = x.^2;   
    best_fit  = max(fitness_v);
    if (best_fit == highest_f)| all(x==0)
        break;
    end
    
    % Step 3a - selection
    [Selected_C] = roulette(Ch,fitness_v);
    
    % Step 3b - point crossover
    for i=1:size(Selected_C,2)/2
        ps   = [];
        ps   = randperm(size(Selected_C,2));
        h_id = find(ps==size(Selected_C,2));
        ps(h_id) = [];
        l_id = find(ps==1);
        ps(l_id) = [];        
        ap   = ps(1);
        
        if rand(1)<=crossover_prob
            New_Ch(2*i-1,:) = [Selected_C(2*i-1,1:ap) Selected_C(2*i,(ap+1):end)];
            New_Ch(2*i,:)   = [Selected_C(2*i,1:ap) Selected_C(2*i-1,(ap+1):end)];          
        else
            New_Ch(2*i-1,:) = Ch(2*i-1,:);
            New_Ch(2*i,:)   = Ch(2*i,:);
        end
    end   
    
    % Step 3c - mutation
    if rand(1)<=mutation_prob
        iid = randperm(size(New_Ch,1));
        jid = randperm(size(New_Ch,2));
        
        if New_Ch(iid,jid)== 0
             New_Ch(iid,jid) = 1;
        else
             New_Ch(iid,jid) = 0;
        end            
    end
    
    % Step 4 -  replace with new chromosomes
    Ch = New_Ch;
    generation = generation+1;
    
    % Update display and record current best individual
    figure(1);
    Best(generation+1) = best_fit;
    plot(Best); xlabel('Generation'); ylabel('Fitness Values');
    grid on
    title('Fitness Values of Each Generation');
    text(0.5, 0.95, ['Last value = ', num2str(Best(generation+1))], 'Units', 'normalized');
    drawnow;
    
end     
```

</details>



<details>
  <summary>
    The Octave code - roulette.m.
  </summary>

```
% roulette wheel selection
function [Selected_C] = roulette(C,f);
nC = size(C,1);

sum_f = sum(f); %total pie
p     = f./sum_f;

k     = 0;
for i=1:nC
    k = k+p(i);   %to calculate the cummulative probability
    cp(i)=k;      %cumulative probability stored. Cummulative probality of the last value should be 1
end

spointer = rand(1,nC); 
for i=1:nC
    for j=1:nC
        if (cp(j)>=spointer(i))
            Selected_C(i,:) = C(j,:);
            break;
        end
    end
end
```

</details>



### Step 2: Run and examine outputs
1. Run the Octave code - genetic_algorithm_ea.m with Octave IDE.
2. You will observe output generated upon code execution.
3. Examine the outputs of execution. A sample of outputs is as follows.  

![](https://github.com/choojun/2023workshop/blob/master/webimages/2_octave6.png)



4. **Hint**: the resources of the workshop are shared and available at [here](https://github.com/choojun/2023workshop)

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-3.4:-Defuzzification-%5BPython%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-4.2:-Differential-Evolution-(DE)-for-multi-and-many-objectives-%5BOctave%5D)