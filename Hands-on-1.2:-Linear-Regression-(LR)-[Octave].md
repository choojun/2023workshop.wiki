Data Exploration
### Learning outcomes

Upon the hands-on completion, participant will be able
* to understand on basic concept of LR
* to manipulate the LR with Octave programming

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-1.1:-Statistic-and-Chart-%5BOctave%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-1.3:-Euclidean-distance-%5BOctave%5D)

### Requirement: Software and reading
1. Octave with its IDE, see setup details at the section [Setup Octave](https://github.com/choojun/2023workshop/wiki/0.3:-Setup-Octave)
2. Read through references as follows.
   * LR on Wikipedia at URL https://en.wikipedia.org/wiki/Linear_regression
   * t-distribution at URL https://en.wikipedia.org/wiki/Student%27s_t-distribution

### Step 1: Open file and understand code - with sample data
1. Find the file linear_regression_de.m in the directory de_with_octave.
2. Open the file with the Octave IDE. You should see the following lines of code.

<details>
  <summary>
    The Octave code.
  </summary>

```
pkg load statistics

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% In these line of code, a straight line is adapted
% to points on the curve of y = sin(x)
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
y = sin(x)
% generate the artificial data
x = linspace(0, 2, 10)'; y = sin(x);

% ------------------------------------------------------
% perform the linear regression, aiming for a straight line
F = [ones(size(x)), x];
[p, e_var, r, p_var] = LinearRegression(F, y);
Parameters_and_StandardDeviation = [p sqrt(p_var)]
estimated_std = sqrt(mean(e_var))
y_reg = F * p;
figure(10); plot(x, y, '+', x, y_reg)

% ------------------------------------------------------
% perform the linear regression, aiming for a parabola
F = [ones(size(x)), x, x.^2];
[p, e_var, r, p_var] = LinearRegression(F,y);
Parameters_and_StandardDeviation = [p sqrt(p_var)]
estimated_std = sqrt(mean(e_var))
y_reg = F*p;
figure(11); plot(x, y, '+', x, y_reg)

% ------------------------------------------------------
% perform the linear regression, and describe a plane in 3D space
N = 100; x = 2*rand(N,1); y = 3*rand(N,1); z = 2 + 2*x - 1.5*y + 0.5*randn(N, 1);
F = [ones(size(x)), x, y];
p = LinearRegression(F, z)
[x_grid, y_grid] = meshgrid([0:0.1:2], [0:0.2:3]);
z_grid = p(1) + p(2)*x_grid + p(3)*y_grid;
figure(12); plot3(x, y, z, '*')
hold on
mesh(x_grid, y_grid, z_grid)
xlabel('x'); ylabel('y'); zlabel('z');
hold off

% -------------------------------------------------------
% The function LinearRegression() does not determine the confidence intervals
% for the parameters. However, it returns the estimated standard deviations,
% resp. the variances. With these the confidence intervals can be computed,
% using the t-distribution.
[p,~,~,p_var] = LinearRegression(F,z);
alpha = 0.05;
p_CI = p + tinv(1-alpha/2,N-3)*[-sqrt(p_var) +sqrt(p_var)]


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
>> linear_regression_de

y =

   2.8861e-01
   9.8716e-01
   9.7565e-01
   8.4293e-01
   9.8939e-01
   9.6718e-01
   9.3701e-01
   9.4929e-01
   3.8283e-02
   2.2673e-01
   1.8501e-01
   9.2731e-01
   9.8167e-01
   8.3302e-01
   9.9639e-01
   2.0492e-01
   6.0088e-01
   9.5774e-01
   6.7448e-01
   9.1046e-01
   9.2780e-01
   4.5738e-01
   6.4375e-01
   7.9533e-01
   9.4788e-01
   9.6489e-01
   9.9103e-01
   5.9524e-02
   7.2349e-01
   9.6400e-01
   5.5928e-01
   9.5588e-01
   1.2172e-01
   8.2487e-01
   3.7489e-01
   7.3825e-01
   6.3378e-01
   9.9579e-01
   9.7157e-01
   9.1403e-01
   1.2370e-01
   8.5744e-01
   9.0668e-02
   7.7921e-01
   9.8600e-01
   9.0392e-01
   6.7839e-01
   9.9605e-01
   8.4785e-01
   9.9735e-01
   9.4195e-01
   9.9791e-01
   9.5311e-01
   5.4510e-01
   9.6314e-01
   9.2204e-01
   1.7421e-01
   9.9075e-01
   9.9782e-01
   1.9664e-01
   6.7211e-01
   6.0435e-01
   2.4054e-01
   7.9761e-02
   9.1097e-01
   7.0381e-01
   9.3065e-01
   7.9488e-01
   9.8398e-01
   4.3992e-01
   2.5008e-03
   6.9763e-01
   9.6954e-01
   9.1153e-01
   9.7804e-01
   9.6078e-01
   4.0201e-01
   9.9693e-01
   9.9947e-01
   8.7106e-01
   4.8441e-01
   7.0706e-02
   6.7698e-01
   8.7042e-02
   4.3360e-01
   4.0835e-01
   8.0076e-01
   9.1184e-01
   5.4680e-01
   1.1479e-01
   9.9049e-01
   9.9248e-01
   9.1295e-01
   9.7251e-01
   9.8461e-01
   7.2728e-02
   8.1296e-01
   4.2195e-01
   4.6135e-02
   8.2344e-01

Parameters_and_StandardDeviation =

   0.202243   0.091758
   0.477863   0.077345

estimated_std = 0.1561
Parameters_and_StandardDeviation =

  -0.026717   0.015619
   1.250604   0.036370
  -0.386371   0.017506

estimated_std = 0.019865
p =

   1.9166
   2.0163
  -1.4401

p_CI =

   1.6538   2.1793
   1.8441   2.1885
  -1.5524  -1.3279

>>

```
</details>

![](https://github.com/choojun/2023workshop/raw/master/de_with_octave_sample_output/figure10.png)
![](https://github.com/choojun/2023workshop/raw/master/de_with_octave_sample_output/figure11.png)
![](https://github.com/choojun/2023workshop/raw/master/de_with_octave_sample_output/figure12.png)

4. **Hint**: the resources of the workshop are shared and available at [here](https://github.com/choojun/2023workshop)

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-1.1:-Statistic-and-Chart-%5BOctave%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-1.3:-Euclidean-distance-%5BOctave%5D)