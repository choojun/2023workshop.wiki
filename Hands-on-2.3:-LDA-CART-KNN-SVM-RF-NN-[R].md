Neural Computing
### Learning outcomes

Upon the hands-on completion, participant will be able
* to understand on the way of adopting developed algorithms (open source) from R package - **caret**, i.e. Linear Discriminant Analysis (LDA), Classification and Regression Tree (CART), k-Nearest Neighbor (kNN), Support Vector Machine (SVM) and Random Forest (RF) networks, in neural computing
* to manipulate the LDA, CART, kNN, SVM and RF networks with R programming

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.2:-Multi-Layer-Perceptron-(MLP)-NN-%5BR%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.4:-Linear-Classifier-(LC)-NN-%5BPython%5D)

### Requirement: Software and reading
1. VS Code with extension REditorSupport, see setup details at the section [Setup R](https://github.com/choojun/2023workshop/wiki/0.2:-Setup_R)
2. Read through references as follows.
   * LDA on Wikipedia at URL https://en.wikipedia.org/wiki/Linear_discriminant_analysis
   * LDA Sample code at RPubs at URL https://rpubs.com/maulikpatel/229684
   * LDA on YouTube clip at URL https://www.youtube.com/watch?v=C0u_v7vEDBY
   * CART on Wikipedia at URL https://en.wikipedia.org/wiki/Decision_tree_learning
   * CART Sample code at RPubs at URL https://rpubs.com/maulikpatel/229337
   * CART on YouTube clip at URL https://www.youtube.com/watch?v=HC3Z5wXPVOM
   * kNN on Wikipedia at URL https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm
   * kNN Sample code at RPubs at URL https://rpubs.com/njvijay/16444
   * kNN on YouTube clip at URL https://www.youtube.com/watch?v=UqYde-LULfs
   * kNN on YouTube clip (MIT OpenCourseWare) at URL https://www.youtube.com/watch?v=09mb78oiPkA
   * SVM on Wikipedia at URL https://en.wikipedia.org/wiki/Support-vector_machine
   * SVM Sample code at RPubs at URL https://rpubs.com/uky994/593668
   * SVM on YouTube clip (MIT OpenCourseWare) at URL https://www.youtube.com/watch?v=_PwhiWxHK8o
   * SVM on YouTube clip at URL https://www.youtube.com/watch?v=1NxnPkZM9bc
   * RF on Wikipedia at URL https://en.wikipedia.org/wiki/Random_forest
   * RF Sample code at RPubs at URL https://rpubs.com/phamdinhkhanh/389752
   * RF on YouTube clip (MIT OpenCourseWare) at URL https://www.youtube.com/watch?v=ykiTs5MipJU

### Step 1: Open file and understand code - with Iris data
1. Find the file lda_cart_knn_svm_rf_nn.r in the directory nc_with_r.
2. Open the file with the VS Code. You should see the following lines of code.


<details>
  <summary>
    The R code.
  </summary>

```
library(caret)

filename <- "iris.csv"
# load the CSV file from the local directory
dataset <- read.csv(filename, header=TRUE)
# set the column names in the dataset
colnames(dataset) <- c("Sepal.Length","Sepal.Width","Petal.Length","Petal.Width","Species")

# Split Data into Training and Testing randomly
sample_size = floor(0.8*nrow(dataset))
set.seed(7)
picked = sample(seq_len(nrow(dataset)), size = sample_size)
dataset = dataset[picked,]
validation = dataset[-picked,]


cat("------------ data is splited into two randomly\n")

# dimensions of dataset
dim(dataset)
cat("------------ dimensions of dataset\n")
# list types for each attribute
sapply(dataset, class)
cat("------------ list types for each attribute\n")
# take a peek at the first 5 rows of the data
head(dataset)
cat("------------ first 5 rows of the data\n")
# list the levels for the class
levels(dataset$Species)
cat("------------ list the levels for the class\n")
# summarize the class distribution
percentage <- prop.table(table(dataset$Species)) * 100
cbind(freq=table(dataset$Species), percentage=percentage)
cat("------------ summarize the class distribution\n")
# summarize attribute distributions
summary(dataset)
cat("------------ summarize attribute distributions\n")

# split input and output
x <- dataset[,1:4]
y <- dataset[,5]
# boxplot for each attribute on one image
par(mfrow=c(1,4))
  for(i in 1:4) {
    png(paste("feature", c(names(iris)[i]), ".png"))
    boxplot(x[,i], main=names(iris)[i])
    dev.off()
}
cat("------------ boxplot for each attribute on png: feature*.png\n")

# barplot for class breakdown
#windows();plot(y)
# scatterplot matrix
#featurePlot(x=x, y=y, plot="ellipse")
# box and whisker plots for each attribute
#featurePlot(x=x, y=y, plot="box")
# density plots for each attribute by class value
#scales <- list(x=list(relation="free"), y=list(relation="free"))
#featurePlot(x=x, y=y, plot="density", scales=scales)


# Run algorithms using 10-fold cross validation
control <- trainControl(method="cv", number=10)
metric <- "Accuracy"
# LDA - linear algorithms
set.seed(7)
fit.lda <- train(Species~., data=dataset, method="lda", metric=metric, trControl=control)
# CART - nonlinear algorithms
set.seed(7)
fit.cart <- train(Species~., data=dataset, method="rpart", metric=metric, trControl=control)
# kNN
set.seed(7)
fit.knn <- train(Species~., data=dataset, method="knn", metric=metric, trControl=control)
# SVM
set.seed(7)
fit.svm <- train(Species~., data=dataset, method="svmRadial", metric=metric, trControl=control)
# Random Forest
set.seed(7)
fit.rf <- train(Species~., data=dataset, method="rf", metric=metric, trControl=control)
cat("------------ Run algorithms using 10-fold cross validation\n")



# summarize accuracy of models
results <- resamples(list(lda=fit.lda, cart=fit.cart, knn=fit.knn, svm=fit.svm, rf=fit.rf))
summary(results)
cat("------------ summarize accuracy of models\n")

# compare accuracy of models
png("result.png")
dotplot(results)
dev.off()
cat("------------ compare accuracy of models: result.png\n")

# summarize best model
print(fit.lda)
cat("------------ summarize best model\n")


# The LDA was the most accurate model. Now we want to get an idea of the accuracy of the model on our validation set. This will give us an independent final check on the accuracy of the best model. It is valuable to keep a validation set just in case you made a slip during such as overfitting to the training set or a data leak. Both will result in an overly optimistic result.
# We can run the LDA model directly on the validation set and summarize the results in a confusion matrix.

# estimate skill of LDA on the validation dataset
predictions <- predict(fit.lda, validation)
confusionMatrix(predictions, as.factor(validation$Species))
cat("------------ estimate skill of LDA on the validation dataset\n")

# We can see that the accuracy is 100%. It was a small validation dataset (20%), but this result is within our expected margin of 97% +/-4% suggesting we may have an accurate and a reliably accurate model.

```

</details>


### Step 2: Run and examine outputs
1. Run the R code with VS Code (by highlighting lines and Ctrl-Enter). 
2. You will observe several new files, named as feature*.png and result.png, created upon the execution. 
3. Examine the outputs of execution. 

<details>
  <summary>
    A sample of outputs.
  </summary>

```
------------ data is splitted into two randomly

[1] 120   5

------------ dimensions of dataset

Sepal.Length  Sepal.Width Petal.Length  Petal.Width      Species 
   "numeric"    "numeric"    "numeric"    "numeric"  "character" 

------------ list types for each attribute

    Sepal.Length Sepal.Width Petal.Length Petal.Width         Species
42           4.5         2.3          1.3         0.3     Iris-setosa
103          7.1         3.0          5.9         2.1  Iris-virginica
15           5.8         4.0          1.2         0.2     Iris-setosa
118          7.7         3.8          6.7         2.2  Iris-virginica
136          7.7         3.0          6.1         2.3  Iris-virginica
67           5.6         3.0          4.5         1.5 Iris-versicolor
    
------------ first 5 rows of the data
------------ list the levels for the class    

                freq percentage
Iris-setosa       40   33.33333
Iris-versicolor   39   32.50000
Iris-virginica    41   34.16667

------------ summarize the class distribution 

  Sepal.Length    Sepal.Width     Petal.Length    Petal.Width      Species
 Min.   :4.400   Min.   :2.000   Min.   :1.000   Min.   :0.100   Length:120        
 1st Qu.:5.100   1st Qu.:2.800   1st Qu.:1.575   1st Qu.:0.300   Class :character  
 Median :5.800   Median :3.000   Median :4.400   Median :1.300   Mode  :character  
 Mean   :5.885   Mean   :3.042   Mean   :3.779   Mean   :1.198
 3rd Qu.:6.500   3rd Qu.:3.300   3rd Qu.:5.100   3rd Qu.:1.800
 Max.   :7.900   Max.   :4.400   Max.   :6.900   Max.   :2.500

------------ summarize attribute distributions
------------ boxplot for each attribute on png: feature*.png
------------ Run algorithms using 10-fold cross validation

Call:
summary.resamples(object = results)

Models: lda, cart, knn, svm, rf 
Number of resamples: 10

Accuracy
          Min.   1st Qu.    Median      Mean 3rd Qu. Max. NA's
lda  0.9166667 0.9375000 1.0000000 0.9750000       1    1    0
cart 0.8333333 0.9166667 0.9166667 0.9333333       1    1    0
knn  0.9166667 0.9166667 1.0000000 0.9666667       1    1    0
svm  0.8333333 0.9166667 1.0000000 0.9583333       1    1    0
rf   0.8333333 0.9166667 0.9583333 0.9416667       1    1    0

Kappa
      Min. 1st Qu. Median   Mean 3rd Qu. Max. NA's
lda  0.875 0.90625 1.0000 0.9625       1    1    0
cart 0.750 0.87500 0.8750 0.9000       1    1    0
knn  0.875 0.87500 1.0000 0.9500       1    1    0
svm  0.750 0.87500 1.0000 0.9375       1    1    0
rf   0.750 0.87500 0.9375 0.9125       1    1    0

------------ summarize accuracy of models
------------ compare accuracy of models: result.png
Linear Discriminant Analysis 

120 samples
  4 predictor
  3 classes: 'Iris-setosa', 'Iris-versicolor', 'Iris-virginica' 

No pre-processing
Resampling: Cross-Validated (10 fold)
Summary of sample sizes: 108, 109, 108, 108, 108, 108, ... 
Resampling results:

  Accuracy  Kappa
  0.975     0.9625

------------ summarize best model

Confusion Matrix and Statistics

                 Reference
Prediction        Iris-setosa Iris-versicolor Iris-virginica
  Iris-setosa               8               0              0
  Iris-versicolor           0               8              1
  Iris-virginica            0               0              9

Overall Statistics

               Accuracy : 0.9615
                 95% CI : (0.8036, 0.999)
    No Information Rate : 0.3846
    P-Value [Acc > NIR] : 6.92e-10

                  Kappa : 0.9422

 Mcnemar's Test P-Value : NA

Statistics by Class:

                     Class: Iris-setosa Class: Iris-versicolor Class: Iris-virginica
Sensitivity                      1.0000                 1.0000                0.9000
Specificity                      1.0000                 0.9444                1.0000
Pos Pred Value                   1.0000                 0.8889                1.0000
Neg Pred Value                   1.0000                 1.0000                0.9412
Prevalence                       0.3077                 0.3077                0.3846
Detection Rate                   0.3077                 0.3077                0.3462
Detection Prevalence             0.3077                 0.3462                0.3462
Balanced Accuracy                1.0000                 0.9722                0.9500

------------ estimate skill of LDA on the validation dataset
```

</details>

![](https://github.com/choojun/2023workshop/raw/master/nc_with_r_sample_output/feature%20Petal.Length%20.png)
![](https://github.com/choojun/2023workshop/raw/master/nc_with_r_sample_output/feature%20Petal.Width%20.png)
![](https://github.com/choojun/2023workshop/raw/master/nc_with_r_sample_output/feature%20Sepal.Length%20.png)
![](https://github.com/choojun/2023workshop/raw/master/nc_with_r_sample_output/feature%20Sepal.Width%20.png)
![](https://github.com/choojun/2023workshop/raw/master/nc_with_r_sample_output/result.png)

4. **Hint**: the resources of the workshop are shared and available at [here](https://github.com/choojun/2023workshop)

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.2:-Multi-Layer-Perceptron-(MLP)-NN-%5BR%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.4:-Linear-Classifier-(LC)-NN-%5BPython%5D)