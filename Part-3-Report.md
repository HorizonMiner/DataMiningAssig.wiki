# 1. Exploratory Data Analysis
The dataset chosen is from Kaggle, provided by Otto Group. The dataset contains 93 features which for more than 200, 000 products, separated into train and test set. Here, we only focus on the train set because the target of classification is provided for accuracy checking. The train set will be subset into training set and testing set with ratio 7:3.

## 1.1 Loading Required Library
```r
library(ggplot2) # ggplot
library(rpart) # rpart, printcp, prune
library(e1071) # naiveBayes
library(nnet) # nnet
library(caret) # confusionMatrix
library(devtools) # source_url
```

## 1.2 Preparation Of Data
```r
# Read dataset
dataset <- read.csv(file = "dataset/train.csv", header = TRUE, stringsAsFactors = FALSE)

# Dimension of train set:
dim(dataset) # 61878    95

# Content of train set:
dataset[1:6,1:5, with =F]
```

## 1.3 Exploratory Plots
### 1.3.1 Importance of features
```r
featureImpTrain <- data.frame(features = colnames(dataset)[1:93], count = colSums((dataset)[1:93]))
ggplot(featureImpTrain, aes(x = reorder(features, count), y = count)) + 
  geom_bar(stat = "identity", fill='red', color="darkred") + 
  theme(axis.text.x = element_text(angle = 90, hjust = 1)) + 
  ggtitle("Importance of Features") +
  labs(x = "Feature Counts", y = "Features") +
  coord_flip()
```

![Importance of Features](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part3/Images/featureImportance.png)

### 1.3.2 Count of each target
```r
target <- table(dataset$target)
target <- data.frame(target)
ggplot(target, aes(x = Var1, y = Freq)) + 
  geom_bar(stat = "identity", fill = rainbow(9)) + 
  theme(axis.text.x = element_text(angle = 90, hjust = 1)) + 
  ggtitle("Targets Count") +
  labs(x = "Target", y = "Counts")
```

![Count of Each Target](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part3/Images/targetCount.png)

# 2. Pre-processing
```r
# Checking NAs
apply(dataset, 2, function(x) sum(is.na(x))) # 0 for all columns

# Drop id column
dataset <- subset(x = dataset, select = -c(1))

# Convert target as factor
dataset$target <- as.factor(dataset$target)

# Split into training set and test set
set.seed(999)
dataset.sub <- sample(1:nrow(dataset), floor(nrow(dataset) * 0.7))
train <- dataset[dataset.sub,]
test <- dataset[-dataset.sub,]

# Dimension Of data frame 'train':
dim(train) # 43314    94

# Dimension of data frame 'test':
dim(test) # 18564    94
```

# 3. Classification Models Construction
## 3.1 Decision Tree

### 3.1.1 Decision Tree without Pruning
```r
# Build model
dt.model <- rpart(formula = target~., data = train, method = "class")

# Visualise model
plot(dt.model); text(dt.model)
```

![Tree Before Prune](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part3/Images/treeBeforePrune.png)

```r
# Predict without pruning
dt.predict <- predict(dt.model, test[1:93], type = "class")

# Confusion Matrix
confusionMatrix(dt.predict, test$target)
# Accuracy : 0.613 
```

### 3.1.2 Decision Tree with Pruning
```r
# Cost-complexity pruning
printcp(x = dt.model)

# Get CP with lowest xerror
opt <- which.min(dt.model$cptable[, 'xerror'])
cp <- dt.model$cptable[opt, 'CP']

# Prune tree
dt.pruned.model <- prune(tree = dt.model, cp = cp)

# Visualise pruned tree
plot(dt.pruned.model); text(dt.pruned.model)
```

![Tree After Prune](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part3/Images/treeAfterPrune.png)

```r
# Predict with pruning
dt.pruned.predict <- predict(dt.pruned.model, test[1:93], type = "class")

# Confusion Matrix
confusionMatrix(dt.pruned.predict, test$target)
# Accuracy : 0.6059
```

## 3.2 Naive Bayes
```r
# Build model
nb.model <- naiveBayes(formula = target~., data = train, type = "class")

# Predict
nb.predict <- predict(nb.model, test[1:93], type = "class")

# Confusion Matrix
confusionMatrix(nb.predict, test$target)
# Accuracy : 0.5852
```

## 3.3 Artificial Neural Networks (ANN)
```r
# Build model
ann.model <- nnet(target~., train, size = 9, maxit = 2160)

# Plot neural net
source_url('https://gist.githubusercontent.com/fawda123/7471137/raw/466c1474d0a505ff044412703516c34f1a4684a5/nnet_plot_update.r')
plot.nnet(ann.model)

# Predict
ann.predict <- predict(ann.model, test[1:93], type = "class")

# Confusion Matrix
confusionMatrix(ann.predict, test$target)
# Accuracy : 0.7672
```
The number of iteration is first set to 10000 and being tested until the result is converged (at iteration 2160).
```
...
...
iter2100 value 23955.203447
iter2110 value 23955.103075
iter2120 value 23955.056588
iter2130 value 23954.970567
iter2140 value 23954.961361
iter2150 value 23954.950169
iter2160 value 23954.884633
final  value 23954.882802 
converged
```
