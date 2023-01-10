Fuzzy Computing
### Learning outcomes

Upon the hands-on completion, participant will be able
* to understand on the way of adopting developed algorithm (open source) from Python library - **scikit-fuzzy** in fuzzy computing
* to manipulate the defuzzification with Python programming on trapezoidal membership

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-3.3:-Fuzzy-C-Means-Clustering-(FCMeans)-%5BPython%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-4.1:-Genetic-Algorithm-(GA)-for-single-objective-%5BOctave%5D)

### Requirement: Software and reading
1. VS Code with extension Microsoft Python, see setup details at the section [Setup Python Tensorflow](https://github.com/choojun/2023workshop/wiki/0.1:-Setup-Python-Tensorflow)
2. Read through references as follows.
   * Trapezoidal rule on Wikipedia at URL https://en.wikipedia.org/wiki/Trapezoidal_rule
   * Membership function on Wikipedia at URL https://en.wikipedia.org/wiki/Membership_function_(mathematics)
   * Scikit-Fuzzy on YouTube clip at URL https://www.youtube.com/watch?v=qUQf1JxnTnY

### Step 1: Open file and understand code - with sensor data
1. Find the file defuzzification.ipynb in the directory fc_with_python.
2. Open the file with the Jupyter Notebook/VS Code. You should see the following lines of code.


<details>
  <summary>
    The Python code.
  </summary>

```

# Fuzzy logic calculations are excellent tools, 
# but to use them the fuzzy result must be converted back into a single number.
# This is known as defuzzification.

import numpy as np
import matplotlib.pyplot as plt
import skfuzzy as fuzz

# Generate trapezoidal membership function on range [0, 1]
x = np.arange(0, 5.05, 0.1)
mfx = fuzz.trapmf(x, [2, 2.5, 3, 4.5])

# Defuzzify this membership function five ways
defuzz_centroid = fuzz.defuzz(x, mfx, 'centroid')  # Same as skfuzzy.centroid
defuzz_bisector = fuzz.defuzz(x, mfx, 'bisector')
defuzz_mom = fuzz.defuzz(x, mfx, 'mom')
defuzz_som = fuzz.defuzz(x, mfx, 'som')
defuzz_lom = fuzz.defuzz(x, mfx, 'lom')

# Collect info for vertical lines
labels = ['centroid', 'bisector', 'mean of maximum', 'min of maximum',
          'max of maximum']
xvals = [defuzz_centroid,
         defuzz_bisector,
         defuzz_mom,
         defuzz_som,
         defuzz_lom]
colors = ['r', 'b', 'g', 'c', 'm']
ymax = [fuzz.interp_membership(x, mfx, i) for i in xvals]

# Display and compare defuzzification results against membership function
plt.figure(figsize=(8, 5))

plt.plot(x, mfx, 'k')
for xv, y, label, color in zip(xvals, ymax, labels, colors):
    plt.vlines(xv, 0, y, label=label, color=color)
plt.ylabel('Fuzzy membership')
plt.xlabel('Universe variable (arb)')
plt.ylim(-0.1, 1.1)
plt.legend(loc=2)

plt.show()

```

</details>


### Step 2: Run and examine outputs
1. Run the Python code with Jupyter Notebook/VS Code (code cell by code cell using Ctrl-Alt-Enter). 
2. You will observe output generated upon each code cell execution. 
3. Examine the outputs of execution. (Please download the file [pdf](https://github.com/choojun/2023workshop/raw/master/fc_with_python_sample_output/defuzzification%20-%20Jupyter%20Notebook.pdf) to view it.)


4. **Hint**: the resources of the workshop are shared and available at [here](https://github.com/choojun/2023workshop)

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-3.3:-Fuzzy-C-Means-Clustering-(FCMeans)-%5BPython%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-4.1:-Genetic-Algorithm-(GA)-for-single-objective-%5BOctave%5D)