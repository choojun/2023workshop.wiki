Fuzzy Computing
### Learning outcomes

Upon the hands-on completion, participant will be able
* to understand on the formation of membership function.
* to manipulate the Java application with the jFuzzyLogic library (available download from URL https://github.com/pcingola/jFuzzyLogic). Note that jFuzzyLogic library is implemented in Java, thus the package is platform independent. [ANTLR](http://www.r-5.org/files/books/computers/compilers/writing/Terence_Parr-The_Definitive_ANTLR_Reference-EN.pdf) is used to generate Java code for a lexer and parser based on the Fuzzy Control Language (FCL) grammar definition.

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.7:-Adaptive-resonance-theory-(ART)-NN-%5BOctave%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-3.2:-Membership-function-%5BJava%5D)

### Requirement: Software and reading
1. Familiar with issuing commands in the Command Prompt (Windows) or the Terminal (Mac/Linux/Unix)
2. Eclipse IDE, see setup details at the section [Setup Java Eclipse Weka MOA](https://github.com/choojun/2023workshop/wiki/0.4:-Setup-Java-Eclipse-Weka-MOA)
3. Read through references as follow
   * Fuzzy sets on Wikipedia at URL https://en.wikipedia.org/wiki/Fuzzy_set
   * Membership function on Wikipedia at URL https://en.wikipedia.org/wiki/Membership_function_(mathematics)
   * P. Cingolani and J. Alcalá-Fdez, "jFuzzyLogic: a robust and flexible Fuzzy-Logic inference system language implementation," 2012 IEEE International Conference on Fuzzy Systems, Brisbane, QLD, 2012, pp. 1-8. https://doi.org/10.1109/FUZZ-IEEE.2012.6251215

### Step 1: Solution for Product Quality, Market Segmentation and Price
1. Suppose that you have studied your manufacturing product well, and have defined your IF-THEN rules on a particular product into a file named product.fcl (as given below). Note that it, i.e. FCL code, is adapted from the reference article. 
2. Find the sub-directory jFuzzyLogic in the directory fc_with_java. It consists a binary of the jFuzzyLogic library (version 3.3) and required FCL file - product.fcl.


<details>
  <summary>
    The FCL file - product.fcl
  </summary>
  details

```
FUNCTION_BLOCK product

VAR_INPUT
	productQuality : REAL;
	marketSegmentation : REAL;
END_VAR

VAR_OUTPUT
	sellingPrice : REAL;
END_VAR

FUZZIFY productQuality
	TERM poor := (0, 1) (4, 0) ;
	TERM good := (1, 0) (4,1) (6,1) (9,0);
	TERM excellent := (6, 0) (9, 1);
END_FUZZIFY

FUZZIFY marketSegmentation
	TERM badCoverage := (0, 1) (1, 1) (3,0);
	TERM goodCoverage := (7,0) (9,1);
END_FUZZIFY

DEFUZZIFY sellingPrice
	TERM cheap := (0,0) (5,1) (10,0);
	TERM average := (10,0) (15,1) (20,0);
	TERM generous := (20,0) (25,1) (30,0);
	METHOD : COG; // Center of Gravity
END_DEFUZZIFY

RULEBLOCK rules
	Rule 1: IF productQuality IS poor OR marketSegmentation IS badCoverage THEN sellingPrice IS cheap;
	Rule 2: IF productQuality IS good THEN sellingPrice IS average;
	Rule 3: IF productQuality IS excellent AND marketSegmentation IS goodCoverage THEN sellingPrice IS generous;
END_RULEBLOCK

END_FUNCTION_BLOCK
```
</details>


### Step 2: Run and examine outputs
1. Run the the following command using the Command Prompt (Windows) or the Terminal (Mac/Linux/Unix).
2. Line charts will be created as output upon the execution.
3. Examine those charts with IF-THEN rules in file - product.fcl.

```
java -jar jFuzzyLogic.jar product.fcl
```

![](https://github.com/choojun/2023workshop/blob/master/webimages/3_membership1.png)


### Step 3: Extension solution - with animation progression
1. Find the sub-directory membership in the directory fc_with_java. It consists a Maven-based Java project (for Eclipse IDE) and required FCL file - product.fcl.
2. Import the prepared project (from the uncompressed directory) into Eclipse IDE, via  File - Import - Existing Maven Projects.

   ![](https://github.com/choojun/2023workshop/blob/master/webimages/3_eclipse_import6.png)
3. Choose the said sub-directory membership, and ensure that the Check Box is checked before clicking on the Finish button 

   ![](https://github.com/choojun/2023workshop/blob/master/webimages/3_eclipse_import7.png)  
4. Include the file jFuzzyLogic.jar as part of the Java project (right click jFuzzyLogic.jar - Build Path - Add to Build Path). You should observe those compilation errors gone after performed this step.

   ![](https://github.com/choojun/2023workshop/blob/master/webimages/3_eclipse_import8.png) 
5. Open the file Animation.java, and click on the Java Application (right click Animation.java - Run As - Java Application) to run the Java source code.
6. Suppose that you should see the progression of indicator (across three charts of marketSegmentation, productQuality and sellingPrice) upon the success of Java application running  

   ![](https://github.com/choojun/2023workshop/blob/master/webimages/3_eclipse_import5.png)  

7. **Hint**: the resources of the workshop are shared and available at [here](https://github.com/choojun/2023workshop)

[![](https://github.com/choojun/2023workshop/raw/master/webimages/previous.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-2.7:-Adaptive-resonance-theory-(ART)-NN-%5BOctave%5D)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/home.png)](https://github.com/choojun/2023workshop/wiki)
[![](https://github.com/choojun/2023workshop/raw/master/webimages/next.png)](https://github.com/choojun/2023workshop/wiki/Hands-on-3.2:-Membership-function-%5BJava%5D)
