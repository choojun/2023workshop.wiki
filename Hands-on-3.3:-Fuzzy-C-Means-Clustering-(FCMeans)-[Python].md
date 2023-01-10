Fuzzy Computing
### Learning outcomes

Upon the hands-on completion, participant will be able
* to understand on the way of adopting developed algorithm (open source) from Python library - **scikit-fuzzy**, i.e. FCMeans, in fuzzy computing
* to manipulate the FCMeans with Python programming for predict cluster membership based on sample data

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-3.2:-Membership-function-%5BJava%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-3.4:-Defuzzification-%5BPython%5D)

### Requirement: Software and reading
1. VS Code with extension Microsoft Python, see setup details at the section [Setup Python Tensorflow](https://github.com/choojun/2023workshop/wiki/0.1:-Setup-Python-Tensorflow)
2. Read through references as follows.
   * Fuzzy clustering on Wikipedia at URL https://en.wikipedia.org/wiki/Fuzzy_clustering
   * Membership function on Wikipedia at URL https://en.wikipedia.org/wiki/Membership_function_(mathematics)
   * Scikit-Fuzzy on YouTube clip at URL https://www.youtube.com/watch?v=qUQf1JxnTnY

### Step 1: Open file and understand code - with sensor data
1. Find the file fuzzy_c_means_clustering.ipynb in the directory fc_with_python.
2. Open the file with the Jupyter Notebook/VS Code. You should see the following lines of code.


<details>
  <summary>
    The Python code.
  </summary>

```

import numpy as np
import matplotlib.pyplot as plt
import skfuzzy as fuzz

colors = ['b', 'orange', 'g', 'r', 'c', 'm', 'y', 'k', 'Brown', 'ForestGreen']

# Define three cluster centers
centers = [[4, 2],
           [1, 7],
           [5, 6]]

# Define three cluster sigmas in x and y, respectively
sigmas = [[0.8, 0.3],
          [0.3, 0.5],
          [1.1, 0.7]]

# Generate test data
np.random.seed(7)  # Set seed for reproducibility
xpts = np.zeros(1)
ypts = np.zeros(1)
labels = np.zeros(1)
for i, ((xmu, ymu), (xsigma, ysigma)) in enumerate(zip(centers, sigmas)):
    xpts = np.hstack((xpts, np.random.standard_normal(200) * xsigma + xmu))
    ypts = np.hstack((ypts, np.random.standard_normal(200) * ysigma + ymu))
    labels = np.hstack((labels, np.ones(200) * i))

# Visualize the test data
fig0, ax0 = plt.subplots()
for label in range(3):
    ax0.plot(xpts[labels == label], ypts[labels == label], '.',
             color=colors[label])
ax0.set_title('Test data: 200 points x3 clusters.')

# Above is our test data. We see three distinct blobs. 
# However, what would happen if we didn’t know how many clusters we should expect?
# Perhaps if the data were not so clearly clustered?
# Let’s try clustering our data several times, with between 2 and 9 clusters.

# Set up the loop and plot
fig1, axes1 = plt.subplots(3, 3, figsize=(8, 8))
alldata = np.vstack((xpts, ypts))
fpcs = []

for ncenters, ax in enumerate(axes1.reshape(-1), 2):
    cntr, u, u0, d, jm, p, fpc = fuzz.cluster.cmeans(
        alldata, ncenters, 2, error=0.005, maxiter=1000, init=None)

    # Store fpc values for later
    fpcs.append(fpc)

    # Plot assigned clusters, for each data point in training set
    cluster_membership = np.argmax(u, axis=0)
    for j in range(ncenters):
        ax.plot(xpts[cluster_membership == j],
                ypts[cluster_membership == j], '.', color=colors[j])

    # Mark the center of each fuzzy cluster
    for pt in cntr:
        ax.plot(pt[0], pt[1], 'rs')

    ax.set_title('Centers = {0}; FPC = {1:.2f}'.format(ncenters, fpc))
    ax.axis('off')

fig1.tight_layout()

# The Fuzzy Partition Coefficient (FPC) is defined on the range from 0 to 1, with 1 being best. 
# It is a metric which tells us how cleanly our data is described by a certain model. 
# Next we will cluster our set of data - which we know has three clusters - several times, 
# with between 2 and 9 clusters. We will then show the results of the clustering, 
# and plot the fuzzy partition coefficient. When the FPC is maximized, our data is described best.

fig2, ax2 = plt.subplots()
ax2.plot(np.r_[2:11], fpcs)
ax2.set_xlabel("Number of centers")
ax2.set_ylabel("Fuzzy partition coefficient")

# As we can see from above FPC result, the ideal number of centers is 3. 
# This isn’t news for our contrived example, 
# but having the FPC available can be very useful when the structure of your data is unclear.

# Note that we started with two centers, not one; 
# clustering a dataset with only one cluster center is the trivial solution 
# and will by definition return FPC == 1.

# Next step, we wish to fit new points into an existing model. This is known as prediction.
# It requires both an existing model and new data to be classified.

# We know our best model has three cluster centers. 
# We’ll rebuild a 3-cluster model for use in prediction, generate new uniform data, 
# and predict which cluster to which each new data point belongs.

# Regenerate fuzzy model with 3 cluster centers - note that center ordering
# is random in this clustering algorithm, so the centers may change places
cntr, u_orig, _, _, _, _, _ = fuzz.cluster.cmeans(
    alldata, 3, 2, error=0.005, maxiter=1000)

# Show 3-cluster model
fig2, ax2 = plt.subplots()
ax2.set_title('Trained model')
for j in range(3):
    ax2.plot(alldata[0, u_orig.argmax(axis=0) == j],
             alldata[1, u_orig.argmax(axis=0) == j], 'o',
             label='series ' + str(j))
ax2.legend()

# We generate uniformly sampled data over this field and classify it via cmeans_predict, 
# incorporating it into the pre-existing model.

# Generate uniformly sampled data spread across the range [0, 10] in x and y
newdata = np.random.uniform(0, 1, (1100, 2)) * 10

# Predict new cluster membership with `cmeans_predict` as well as
# `cntr` from the 3-cluster model
u, u0, d, jm, p, fpc = fuzz.cluster.cmeans_predict(
    newdata.T, cntr, 2, error=0.005, maxiter=1000)

# Plot the classified uniform data. Note for visualization the maximum
# membership value has been taken at each point (i.e. these are hardened,
# not fuzzy results visualized) but the full fuzzy result is the output
# from cmeans_predict.
cluster_membership = np.argmax(u, axis=0)  # Hardening for visualization

fig3, ax3 = plt.subplots()
ax3.set_title('Random points classifed according to known centers')
for j in range(3):
    ax3.plot(newdata[cluster_membership == j, 0],
             newdata[cluster_membership == j, 1], 'o',
             label='series ' + str(j))
ax3.legend()
plt.show()


```

</details>


### Step 2: Run and examine outputs
1. Run the Python code with Jupyter Notebook/VS Code (code cell by code cell using Ctrl-Alt-Enter). 
2. You will observe output generated upon each code cell execution. 
3. Examine the outputs of execution. (Please download the file [pdf](https://github.com/choojun/2023workshop/raw/master/fc_with_python_sample_output/fuzzy_c_means_clustering%20-%20Jupyter%20Notebook.pdf) to view it.)


4. **Hint**: the resources of the workshop are shared and available at [here](https://github.com/choojun/2023workshop)

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-3.2:-Membership-function-%5BJava%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-3.4:-Defuzzification-%5BPython%5D)
