Neural Computing
### Learning outcomes

Upon the hands-on completion, participant will be able
* to understand on the concept of SOM in neural computing
* to manipulate the SOM network with R programming

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.5:-Long-Short-Term-Memory-(LSTM)-NN-%5BPython%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.7:-Adaptive-resonance-theory-(ART)-NN-%5BOctave%5D)

### Requirement: Software and reading
1. VS Code with extension REditorSupport, see setup details at the section [Setup R](https://github.com/choojun/2023workshop/wiki/0.2:-Setup-R)
2. Read through references as follows.
   * Wikipedia at URL https://en.wikipedia.org/wiki/Self-organizing_map
   * Matlab documentation at URL https://www.mathworks.com/help/nnet/ug/cluster-with-self-organizing-map-neural-network.html
   * Coursera clip at URL https://www.coursera.org/learn/network-biology/lecture/WtDXU/self-organizing-maps

### Step 1: Open file and understand code - with sample data
1. Find the file self_organizing_map_nn.r in the directory nc_with_r. 
2. Open the file with the VS Code. You should see the following lines of code.

<details>
  <summary>
    The R code.
  </summary>

```
rm(list = ls())
#In this version, learning rate and neighborhood are constant
#Step 1: insert input
X <- matrix(data = c(1, 1, 1, 2, 1, 3, 2, 1, 2, 2, 2, 3, 3, 1, 3, 2, 3, 3),
    nrow = 9, ncol = 2, byrow = TRUE)

#Step 2: initialize weights
Nodes  = matrix(data = c(-0.45, 0.1, 0.18, 0.55, 0.65, -0.12, 0.2, -0.35, 0.3, 0.07, 0.15, -0.20, -0.02, -0.05, -0.25, -0.08, 0.44, 0.45), 
    nrow = 9, ncol = 2, byrow = TRUE)
alpha  <- 0.2
radius <- 2

#list all neighbourhood scores from the location of a winning node
N1 <- matrix(data = c(0, 1, 2, 1, 1, 2, 2, 2, 2),
    nrow = 3, ncol = 3, byrow = TRUE)
N2 <- matrix(data = c(1, 1, 2, 0, 1, 2, 1, 1, 2),
    nrow = 3, ncol = 3, byrow = TRUE)
N3 <- matrix(data = c(2, 2, 2, 1, 1, 2, 0, 1, 2),
    nrow = 3, ncol = 3, byrow = TRUE)
N4 <- matrix(data = c(1, 0, 1, 1, 1, 1, 2, 2, 2),
    nrow = 3, ncol = 3, byrow = TRUE)
N5 <- matrix(data = c(1, 1, 1, 1, 0, 1, 1, 1, 1),
    nrow = 3, ncol = 3, byrow = TRUE)
N6 <- matrix(data = c(2, 2, 2, 1, 1, 1, 1, 0, 1),
    nrow = 3, ncol = 3, byrow = TRUE)
N7 <- matrix(data = c(2, 1, 0, 2, 1, 1, 2, 2, 2),
    nrow = 3, ncol = 3, byrow = TRUE)
N8 <- matrix(data = c(2, 1, 1, 2, 1, 0, 2, 1, 1),
    nrow = 3, ncol = 3, byrow = TRUE)
N9 <- matrix(data = c(2, 2, 2, 2, 1, 1, 2, 1, 0),
    nrow = 3, ncol = 3, byrow = TRUE)

N <- array(0, dim = c(3, 3, 9))
N[, , 1] <- N1
N[, , 2] <- N2
N[, , 3] <- N3
N[, , 4] <- N4
N[, , 5] <- N5
N[, , 6] <- N6
N[, , 7] <- N7
N[, , 8] <- N8
N[, , 9] <- N9

print_oldW <- Nodes
for (i in 1:nrow(X)){
  #array(0, dim=c(3,3,9)) E_distance = sum((ones(size(Nodes,1),1)*X(i,:)- Nodes).^2,2).^(0.5);
  dist_col_sum <- apply(((array(1, dim=c(nrow(Nodes),1))) %*% X[i,] -  Nodes)^2, 1, sum)
  E_distance <- dist_col_sum^0.5

  #Step 4: find winner node
  z <- max(E_distance)
  id <- which(E_distance == z)

  #Determine neighborhood
  Nb <- N[, , id]

  #Step 5:update weights
  for (j in 1:nrow(Nodes)){
    if (Nb[j] <= radius) {
      Nodes[j, ] <- Nodes[j, ] + alpha * (X[i, ] - Nodes[j, ])
    }
}
}

print_newW <- Nodes


cat("%%%%%%%%%%%%%%%%%\n",
    file = "self_organizing_map_outout.txt", append = FALSE)
cat("%% Print output\n",
    file = "self_organizing_map_outout.txt", append = TRUE)
cat("%%%%%%%%%%%%%%%%%\n",
    file = "self_organizing_map_outout.txt", append = TRUE)
cat("-------------------------------------------\n",
    file = "self_organizing_map_outout.txt", append = TRUE)
cat(c("NodeID", "\t", "Old_Weight", "\t", "New_Weight", "\t\n"),
    file = "self_organizing_map_outout.txt", append = TRUE)
for (i in 1:nrow(Nodes)){
  cat(c(i, "\t", t(print_oldW[i,]), "\t", print_newW[i, ], "\t\n"),
    file = "self_organizing_map_outout.txt", append = TRUE)
}
```

</details>

### Step 2: Run and examine outputs
1. Run the R code with VS Code (by highlighting lines and Ctrl-Enter). 
2. You will observe a new file, named as self_organizing_map_outout.txt, created upon the execution. 
3. Examine the file content with any text editor.

<details>
  <summary>
    A sample of outputs.
  </summary>

```
%%%%%%%%%%%%%%%%%
%% Print output
%%%%%%%%%%%%%%%%%
-------------------------------------------
NodeID 	 Old_Weight 	 New_Weight 	
1 	 -0.45 0.1 	 2.0312402944 1.8727246848 	
2 	 0.18 0.55 	 2.11579746304 1.9331226624 	
3 	 0.65 -0.12 	 2.1788797952 1.84319678464 	
4 	 0.2 -0.35 	 2.1184818176 1.8123267072 	
5 	 0.3 0.07 	 2.1319035904 1.86869815296 	
6 	 0.15 -0.2 	 2.1117709312 1.8324593664 	
7 	 -0.02 -0.05 	 2.08895391744 1.8525920256 	
8 	 -0.25 -0.08 	 2.05808384 1.84856549376 	
9 	 0.44 0.45 	 2.15069407232 1.9197008896 
```

</details>

4. **Hint**: the resources of the workshop are shared and available at [here](https://github.com/choojun/2023workshop)

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.5:-Long-Short-Term-Memory-(LSTM)-NN-%5BPython%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.7:-Adaptive-resonance-theory-(ART)-NN-%5BOctave%5D)
