Data Exploration
### Learning outcomes

Upon the hands-on completion, participant will be able
* to understand on the concept of Euclidean distance 
* to manipulate the Euclidean distance with Octave programming

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-1.2:-Linear-Regression-(LR)-%5BOctave%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.1:-Perceptron-neural-network-(NN)-%5BR%5D)

### Requirement: Software and reading
1. Octave with its IDE, see setup details at the section [Setup Octave](https://github.com/choojun/2023workshop/wiki/0.3:-Setup-Octave)
2. Read through references as follows.
   * Wikipedia at URL https://en.wikipedia.org/wiki/Euclidean_distance 
   * Coursera clip at URL https://www.coursera.org/learn/ml-clustering-and-retrieval/lecture/yDJrZ/distance-metrics-euclidean-and-scaled-euclidean

### Step 1: Open file and understand code - with sample data
1. Find the file euclidean_distance_de.m in the directory de_with_octave.
2. Open the file with the Octave IDE. You should see the following lines of code.

<details>
  <summary>
    The Octave code.
  </summary>

```
X = [1 1;1 2; 1 3;2 1;2 2;2 3;3 1;3 2;3 3]
Nodes  = [-0.45 0.1;0.18 0.55;0.65 -0.12;0.2 -0.35;0.3 0.07;0.15 -0.20;-0.02 -0.05;-0.25 -0.08;0.44 0.45];

for i=1:size(X,1)
    % Calculate Euclidean distance between a sample X and all nodes
    E_distance = sum( (ones(size(Nodes,1),1)*X(i,:)- Nodes) . ^2,2) . ^(0.5)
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
>> euclidean_distance_dc

X =

   1   1
   1   2
   1   3
   2   1
   2   2
   2   3
   3   1
   3   2
   3   3

E_distance =

   1.7066
   0.9354
   1.1734
   1.5692
   1.1640
   1.4705
   1.4639
   1.6519
   0.7849

E_distance =

   2.3901
   1.6658
   2.1487
   2.4824
   2.0530
   2.3585
   2.2897
   2.4267
   1.6481

E_distance =

   3.2423
   2.5836
   3.1396
   3.4442
   3.0125
   3.3110
   3.2160
   3.3240
   2.6108

E_distance =

   2.6101
   1.8748
   1.7541
   2.2500
   1.9378
   2.2051
   2.2766
   2.4958
   1.6541

E_distance =

   3.1004
   2.3270
   2.5133
   2.9602
   2.5719
   2.8745
   2.8780
   3.0641
   2.1991

E_distance =

   3.7964
   3.0520
   3.3995
   3.8030
   3.3875
   3.6963
   3.6583
   3.8143
   2.9893

E_distance =

   3.5655
   2.8557
   2.6032
   3.1085
   2.8557
   3.0923
   3.1973
   3.4247
   2.6184

E_distance =

   3.9386
   3.1709
   3.1649
   3.6555
   3.3189
   3.6003
   3.6501
   3.8586
   2.9927

E_distance =

   4.5069
   3.7356
   3.9060
   4.3661
   3.9843
   4.2851
   4.2922
   4.4776
   3.6133

>>

```
</details>

4. **Hint**: the resources of the workshop are shared and available at [here](https://github.com/choojun/2023workshop)

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-1.2:-Linear-Regression-(LR)-%5BOctave%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.1:-Perceptron-neural-network-(NN)-%5BR%5D)