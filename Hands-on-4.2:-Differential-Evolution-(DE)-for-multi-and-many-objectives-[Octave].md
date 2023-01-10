Evolutionary Computing
### Learning outcomes

Upon the hands-on completion, participant will be able
* to understand on the concept of DE in evolutionary computing
* to manipulate the DE with Octave programming

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-4.1:-Genetic-Algorithm-(GA)-for-single-objective-%5BOctave%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)

### Requirement: Software and reading
1. Octave with its IDE, see setup details at the section [Setup Octave](https://github.com/choojun/2023workshop/wiki/0.3:-Setup-Octave)
2. Read through references as follows.
   * Wikipedia at URL https://en.wikipedia.org/wiki/Differential_evolution
   * Article preference-guided evolutionary algorithms for many-objective optimization at URL https://doi.org/10.1016/j.ins.2015.09.015



### Step 1: Open file and understand code - with DTLZ function
1. Find the file differential_evolution_ea.m in the directory ec_with_octave.
2. Open the file with the Octave IDE. You should see the following lines of code.

<details>
  <summary>
    The Octave code - differential_evolution_ea.m.
  </summary>

```
includepaths;
f = @(x) dtlz_range('dtlz1', 2);
xrange = dtlz_range('dtlz1', 2);
[fopt, xopt] = demo_opt(f, xrange)
plot(fopt(1,:), fopt(2,:), '0'), xlabel('obj1'),ylabel('obj2')
d = dtlz_distance(xopt, 'dtlz1');
min(d), mean(d),max(d)

```

</details>






### Step 2: Run and examine outputs
1. Run the Octave code - differential_evolution_ea.m with Octave IDE.
2. You will observe output generated upon code execution (couple of minutes needed).
3. Examine the outputs of execution. (Couple of minutes for execution needed.)
4. **Hint**: the resources of the workshop are shared and available at [here](https://github.com/choojun/2023workshop)

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-4.1:-Genetic-Algorithm-(GA)-for-single-objective-%5BOctave%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)