Data Exploration
### Learning outcomes

Upon the hands-on completion, participant will be able
* to understand on basic concept of statistic 
* to manipulate the statistic values and charts with Octave programming

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/0.4:-Setup-Java-Eclipse-Weka-MOA)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-1.2:-Linear-Regression-(LR)-%5BOctave%5D)

### Requirement: Software and reading
1. Octave with its IDE, see setup details at the section [Setup Octave](https://github.com/choojun/2023workshop/wiki/0.3:-Setup-Octave)
2. Read through references as follows.
   * Mean on Wikipedia at URL https://en.wikipedia.org/wiki/Mean
   * Variance on Wikipedia at URL https://en.wikipedia.org/wiki/Variance
   * Standard deviation on Wikipedia at URL https://en.wikipedia.org/wiki/Standard_deviation
   * Covariance on Wikipedia at URL https://en.wikipedia.org/wiki/Covariance
   * Correlation on Wikipedia at URL https://en.wikipedia.org/wiki/Correlation
   * Bar chart on Wikipedia at URL https://en.wikipedia.org/wiki/Bar_chart
   * Pie chart on Wikipedia at URL https://en.wikipedia.org/wiki/Pie_chart
   * Stem chart on Wikipedia at URL https://en.wikipedia.org/wiki/Stem-and-leaf_display
   * Rose chart on Wikipedia at URL https://en.wikipedia.org/wiki/Wind_rose
   * Stair chart on Wikipedia at URL https://en.wikipedia.org/wiki/Step_function

### Step 1: Open file and understand code - with sample data
1. Find the file statistic_chart_de.m in the directory de_with_octave.
2. Open the file with the Octave IDE. You should see the following lines of code.

<details>
  <summary>
    The Octave code.
  </summary>

```
% Bar chart
ages = 20:27; students = [2 1 4 3 2 2 0 1];
figure(1); bar(ages, students)
axis([19.5 27.5 0 5])
xlabel('age of students '); ylabel('number of students ')
figure(2); barh(ages, students)
axis([0 5 19.5 27.5])
ylabel('age of students '); xlabel('number of students ')

% Pie chart
strength = [55 52 36 28 13 16];
Labels = {'SVP','SP','FDP','CVP','GR','Div'}
figure(3); pie(strength)
figure(4); pie(strength, [0 1 0 0 0 0], Labels)
figure(5); pie3(strength, Labels)

% 2D Stem chart -  a diagram that quickly summarizes data while maintaining the individual data point.
ii = randi(10, 100, 1); % generate 100 random integers between 1 and 10
[anz, cent] = hist(ii, unique(ii)) % count the events
figure(6); stem(cent, anz) % generate a 2D stem graph
xlabel('value '); ylabel('number of events '); axis([0 11, -1 max(anz)+1])

% 3D Stem chart
theta = 0:0.2:6;
figure(7); stem3 (cos (theta), sin (theta), theta);
xlabel('x'); ylabel('y'); zlabel('height ')

% Rose chart - a diagram shows the circular distribution of directional data
% Stair step chart - a diagram is useful for drawing time-history graphs of digitally sampled data.
dataRaw = randi([5 10], 1, 400);
figure(8); rose(dataRaw, 8) % generate rose plot
title('angular histogram with 8 sectors ')
[data, cent] = hist(dataRaw, unique(dataRaw)) % count the events
figure(9); stairs(cent, data) % generate stairstep plot
xlabel('value '); ylabel('number of events ');



% Statistic
x
y = sin(x) % generate some artificial data
MeanValues = [mean(x), mean(y)]
Variances = [var(x), var(y)]
StandardDev = [std(x), std(y)]
Covariance = cov(x, y)
Correlation = corr(x, y)

% Statistic with matrix
N = 5
m = rand(N)
mean(m)
var(m)
std(m)
cov(m)
corrcoef(m)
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
>> statistic_chart_de

Labels =
{
  [1,1] = SVP
  [1,2] = SP
  [1,3] = FDP
  [1,4] = CVP
  [1,5] = GR
  [1,6] = Div
}

anz =

   10    7    7    8   10    8   14   18    8   10

cent =

    1    2    3    4    5    6    7    8    9   10

data =

   63   76   70   56   66   69

cent =

    5    6    7    8    9   10

x =

 Columns 1 through 11:

        0   0.0827   0.1653   0.2480   0.3307   0.4134   0.4960   0.5787   0.6614   0.7441   0.8267

 Columns 12 through 20:

   0.9094   0.9921   1.0748   1.1574   1.2401   1.3228   1.4054   1.4881   1.5708

y =

 Columns 1 through 11:

        0   0.0826   0.1646   0.2455   0.3247   0.4017   0.4759   0.5469   0.6142   0.6773   0.7357

 Columns 12 through 20:

   0.7891   0.8372   0.8795   0.9158   0.9458   0.9694   0.9864   0.9966   1.0000

MeanValues =

   0.7854   0.6294

Variances =

   0.2392   0.1093

StandardDev =

   0.4891   0.3305

Covariance = 0.1579
Correlation = 0.9769
N = 5
m =

   0.498840   0.517047   0.469192   0.603387   0.083095
   0.604871   0.790943   0.868407   0.125534   0.084168
   0.099414   0.677372   0.851974   0.481078   0.762011
   0.355363   0.270214   0.684898   0.967809   0.344470
   0.989212   0.354112   0.490929   0.099225   0.749646

ans =

   0.5095   0.5219   0.6731   0.4554   0.4047

ans =

   0.107816   0.047020   0.036261   0.130199   0.114114

ans =

   0.3284   0.2168   0.1904   0.3608   0.3378

ans =

   1.0782e-01  -1.9936e-02  -3.5440e-02  -7.3353e-02   2.7230e-04
  -1.9936e-02   4.7020e-02   2.7236e-02  -3.8670e-02  -1.7961e-02
  -3.5440e-02   2.7236e-02   3.6261e-02  -4.7695e-03   8.3498e-04
  -7.3353e-02  -3.8670e-02  -4.7695e-03   1.3020e-01  -2.1602e-02
   2.7230e-04  -1.7961e-02   8.3498e-04  -2.1602e-02   1.1411e-01

ans =

   1.0000e+00  -2.7999e-01  -5.6681e-01  -6.1911e-01   2.4549e-03
  -2.7999e-01   1.0000e+00   6.5959e-01  -4.9423e-01  -2.4520e-01
  -5.6681e-01   6.5959e-01   1.0000e+00  -6.9414e-02   1.2980e-02
  -6.1911e-01  -4.9423e-01  -6.9414e-02   1.0000e+00  -1.7723e-01
   2.4549e-03  -2.4520e-01   1.2980e-02  -1.7723e-01   1.0000e+00

>>
```
</details>

![](https://github.com/choojun/2023workshop/raw/master/de_with_octave_sample_output/figure1.png)
![](https://github.com/choojun/2023workshop/raw/master/de_with_octave_sample_output/figure2.png)
![](https://github.com/choojun/2023workshop/raw/master/de_with_octave_sample_output/figure3.png)
![](https://github.com/choojun/2023workshop/raw/master/de_with_octave_sample_output/figure4.png)
![](https://github.com/choojun/2023workshop/raw/master/de_with_octave_sample_output/figure5.png)
![](https://github.com/choojun/2023workshop/raw/master/de_with_octave_sample_output/figure6.png)
![](https://github.com/choojun/2023workshop/raw/master/de_with_octave_sample_output/figure7.png)
![](https://github.com/choojun/2023workshop/raw/master/de_with_octave_sample_output/figure8.png)
![](https://github.com/choojun/2023workshop/raw/master/de_with_octave_sample_output/figure9.png)

4. **Hint**: the resources of the workshop are shared and available at [here](https://github.com/choojun/2023workshop)

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/0.4:-Setup-Java-Eclipse-Weka-MOA)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-1.2:-Linear-Regression-(LR)-%5BOctave%5D)