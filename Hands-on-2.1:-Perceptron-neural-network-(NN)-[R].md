Neural Computing
### Learning outcomes

Upon the hands-on completion, participant will be able
* to understand on the concept of Perceptrons in neural computing
* to manipulate the Perceptron network with R programming

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-1.3:-Euclidean-distance-%5BOctave%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.2:-Multi-Layer-Perceptron-(MLP)-NN-%5BR%5D)

### Requirement: Software and reading
1. VS Code with extension REditorSupport, see setup details at the section [Setup R](https://github.com/choojun/2023workshop/wiki/0.2:-Setup_R)
2. Read through references as follows.
   * Wikipedia at URL https://en.wikipedia.org/wiki/Perceptron
   * Matlab documentation at URL https://www.mathworks.com/help/nnet/ug/perceptron-neural-networks.html
   * Coursera clip at URL https://www.coursera.org/lecture/introduction-to-deep-learning-boulder/perceptron-training-JrPbM
   * YouTube clip st URL https://www.youtube.com/watch?v=YRMvQuutgS8
   * YouTube clip st URL https://www.youtube.com/watch?v=0T57_yjjB58
   * YouTube clip st URL https://www.youtube.com/watch?v=d6nFTN081S8
   * YouTube clip st URL https://www.youtube.com/watch?v=mI6jTc-8sUY

### Step 1: Open file and understand code - with sample data
1. Find the file perceptron_nn.r in the directory nc_with_r.
2. Open the file with the VS Code. You should see the following lines of code.

<details>
  <summary>
    The R code.
  </summary>


```
rm(list=ls())
#bias inclusive, first element
X <- matrix(data = c(-1, 0.1, 0.8, -1, 0.2, 0.7, -1, 0.6, 0.2, -1, 0.7, 0.1),
  nrow = 4, ncol = 3, byrow = TRUE)
X <- t(X)
#class
d <- c(1, 1, 0, 0)
#Initial weight
w <- matrix(data = c(0.1, 0.2, -0.1), nrow = 3, ncol = 1)

tot_e <- 0
print_i <- {}
print_wold <- {}
print_net <- {}
print_y <- {}
print_e <- {}
print_wnew <- {}
print_tot_e <- {}

while(1){
  for (i in 1:nrow(X)) {
    print_i[i] <- i
    print_wold <- w

    #Step 1 - Compute activation level
    net <- t(w) %*% (X[, i])

    #Step 2 - Make prediction
    if (net < 0) {
        y <- 0
        }
    else {
        y <- 1
        }
    print_net[i] <- net
    print_y[i]   <- y

    #Step 3 - Calculate error
    e <- d[i] - y
    print_e[i] <- e
    tot_e <- abs(e) + tot_e
    print_tot_e[i] <- tot_e

    #Step 4 - Update weight
    w <- w + e * X[, i]
    print_wnew <- cbind(print_wnew, w)
  }
  if (tot_e == 0) {
    #Terminate
    break
    }
  else{
    tot_e <- 0 #A new cycle
    print_wnew <- {}
  }
}

cat("%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%\n", file = "perceptron_out.txt",
    append = FALSE)
cat("%%  Ouput on an Excel sheet\n", file = "perceptron_out.txt", append = TRUE)
cat("%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%\n", file = "perceptron_out.txt",
    append = TRUE)
cat("%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%\n",
    file = "perceptron_out.txt", append = TRUE)
cat(c("Input No", "\t", "X", "\t", "w(old)", "\t", "net", "\t", "y", "\t",
    "error", "\t", "w(new)", "\t\n"), file = "perceptron_out.txt",
    append = TRUE)
for (i in 1:nrow(X)){
  cat(c(print_i[i], "\t", t(X[, i]), "\t", t(print_wold[i]), "\t", print_net[i],
  "\t", print_y[i], "\t", print_e[i], "\t", t(print_wnew[, i]), "\t\n"),
  file = "perceptron_out.txt", append = TRUE)
}
```

</details>

### Step 2: Run and examine outputs
1. Run the R code with VS Code (by highlighting lines and Ctrl-Enter). 
2. You will observe a new file, named as perceptron_out.txt, created upon the execution. 
3. Examine the file content with any text editor.

<details>
  <summary>
    A sample of outputs.
  </summary>


```
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%  Ouput on an Excel sheet
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
Input No 	 X 	 w(old) 	 net 	 y 	 error 	 w(new) 	
1 	 -1 0.1 0.8 	 0.1 	 0.27 	 1 	 0 	 0.1 -0.3 0.5 	
2 	 -1 0.2 0.7 	 -0.3 	 0.19 	 1 	 0 	 0.1 -0.3 0.5 	
3 	 -1 0.6 0.2 	 0.5 	 -0.18 	 0 	 0 	 0.1 -0.3 0.5 	
```

</details>

4. **Hint**: the resources of the workshop are shared and available at [here](https://github.com/choojun/2023workshop)

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-1.3:-Euclidean-distance-%5BOctave%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.2:-Multi-Layer-Perceptron-(MLP)-NN-%5BR%5D)