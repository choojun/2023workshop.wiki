Neural Computing
### Learning outcomes

Upon the hands-on completion, participant will be able
* to understand on the concept of ART in neural computing
* to manipulate the ART network with Octave programming

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.6:-Self-Organizing-Map-(SOM)-NN-%5BR%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-3.1:-Membership-function-%5BJava%5D)

### Requirement: Software and reading
1. Octave  with its IDE, see setup details at the section [Setup Octave](https://github.com/choojun/2023workshop/wiki/0.3:-Setup-Octave)
2. Read through references as follows.
   * Wikipedia at URL https://en.wikipedia.org/wiki/Adaptive_resonance_theory
   * Article - Adaptive Resonance Theory: How a brain learns to consciously attend, learn, and recognize a changing world at URL https://doi.org/10.1016/j.neunet.2012.09.017

### Step 1: Open file and understand code - with sample data
1. Find the file adaptive_resonance_theory_nn.m in the directory nc_with_octave.
2. Open the file with the Octave IDE. You should see the following lines of code.

<details>
  <summary>
    The Octave code.
  </summary>

```
a=[0.2 0.3;0.6 0.7];
A=[a 1-a];
w=[1 1 1 1;1 1 1 1];
status(1:2) = 2;

alpha = 0;
beta  = 1;
rho   = 0.70;

for i=1:size(a,1)
    learned  =0;
    while (1)
        while(1)
            %Computation Tj
            Numerator   = min(ones(2,1)*A(i,:),w);
            Denominator = sum(w,2);
            T           = sum(Numerator,2)./Denominator;
            
            id    = find(status==0);
            T(id) = -1;
            %Select winning node
            [x J] = max(T);
            if status(J)~=0
                break;
            end
        end
        
        print_i(i) = i
        print_sample(i,:) = A(i,:)
        print_T(i)        = T(J)
        print_winner(i)   = J
        print_wold(i,:)   = w(J,:);
                        
        %Vigilance test
        result = sum(min(A(i,:),w(J,:)))/sum(A(i,:));
        if result>=rho
            %Learning
            w(J,:) = beta*(min(A(i,:),w(J,:)))+ (1-beta)*w(J,:);
            status(J)=1;
            learned  =1;
            print_wnew(i,:)   = w(J,:)
        else
            status(J)=0
        end
        
        if learned
            %%%%%%%%%%%%%%%%
            % print output
            %%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% No_sample  X                 Winning_HNode   T(J)        Vigilance_Test  UpdateWeight
%print_i(i) print_sample(i,:) print_winner(i) print_T(i)  status(J)       print_wnew(i,:)        
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%                                 
            break;
        end
    end
end       
```

</details>

### Step 2: Run and examine outputs
1. Run the Octave code with Octave IDE.
2. You will observe output generated upon code execution.
3. Examine the outputs of execution.

<details>
  <summary>
    A sample of outputs. 
  </summary>

```
>> adaptive_resonance_theory_nn

print_i = 1
print_sample =

   0.2000   0.3000   0.8000   0.7000

print_T = 0.5000
print_winner = 1
print_wnew =

   0.2000   0.3000   0.8000   0.7000

print_i =

   1   2

print_sample =

   0.2000   0.3000   0.8000   0.7000
   0.6000   0.7000   0.4000   0.3000

print_T =

   0.5000   0.6000

print_winner =

   1   1

status =

   0   2

print_i =

   1   2

print_sample =

   0.2000   0.3000   0.8000   0.7000
   0.6000   0.7000   0.4000   0.3000

print_T =

   0.5000   0.5000

print_winner =

   1   2

print_wnew =

   0.2000   0.3000   0.8000   0.7000
   0.6000   0.7000   0.4000   0.3000

>>

```
</details>

4. **Hint**: the resources of the workshop are shared and available at [here](https://github.com/choojun/2023workshop)

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.6:-Self-Organizing-Map-(SOM)-NN-%5BR%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-3.1:-Membership-function-%5BJava%5D)