# 1. Objectives
Since the dataset is from a bakery, the domain of the dataset can be restaurant. In data mining, association rule mining is very useful in predicting and analyzing the purchase behavior by peeking into the shopping cart or order receipt. It intends to discover the purchase pattern or association between items purchased by customers which enable for useful decision making and effective marketing in order to increase profits and sales. In this report, by applying association rule mining to the dataset, pastries or coffees that may be purchased along when a customer is purchasing one of the pastry or coffees can be discovered so that useful decision can be made to improve current situation.

# 2. Dataset Description
The bakery database consists of 5 tables. The table of interest is Receipt since association mining rule is mainly focused on what are the items purchased by customer. This dataset was obtain from a bakery which located at West Coast of the United States. The bakery chain has a menu of about 40 pastries and 10 coffee drinks. There are four canonical sets and the first one which contains 1000 receipts was chosen for association rule mining task. 

## Datasets
There is no header in the datasets.
The chosen canonical set have three CSV files available for the task:

### 1. 1000-out1.csv
This dataset is represented in sparse vector form.
```r
receiptSparse <- read.csv("Dataset/1000-out1.csv", stringsAsFactors = F, header = F)
```

Dimensions:
```r
dim(receiptSparse) 
```

Output:
```
## [1] 1048    7
```

The first column of the set is receipts' index, followed by the items' index in the receipt. The number of columns is incorrectly identified as 7 instead of 9 because the columns is inconsistent. (Supposed to have only 1000 receipts)

### 2. 1000-out2.csv 
This dataset is represented in binary vetor form.
```r
receiptBinary <- read.csv("Dataset/1000-out2.csv", stringsAsFactors = F, header = F)
```

Dimensions: 
```r 
dim(receiptBinary) 
``` 

Output:
```
## [1] 1000   51
```

The first column of the set is receipts' index, followed by 50 unique items available for selling in the bakery. The 0's and 1's indicating if an item was on a given receipt. There is no header in this dataset. 

### 3. 1000i.csv
This dataset is the CSV version of Item Tables in the database.
```r
itemsTable <- read.csv("Dataset/1000i.csv", stringsAsFactors = F, header = F)
```

Dimensions:
```r
dim(itemsTable)
```

Output:
```
## [1] 3538    3
```

The first column of this set is receipts' index followed by items' index and their quantity.

### 4. goods.csv
The table contains item index, item name, item type, item price and item category.
```r
goods <- read.csv("Dataset/goods.csv", stringsAsFactors = F)
```

## Pre-proccessing
### 1. 1000-out1.csv
Read the dataset with correct number of columns.
```r
receiptSparse <- read.csv("Dataset/1000-out1.csv", stringsAsFactors = T, header = F, col.names = c("ReceiptNo.", "Item1", "Item2", "Item3", "Item4", "Item5", "Item6", "Item7", "Item8"))
```

Dimensions:
```r
dim(receiptSparse)
```

Output:
```
## [1] 1000    9
```

Drop receipt column:
```r
receiptSparse <- receiptSparse[c(-1)]
```

### 2. 1000-out2.csv
Add headers to columns in dataset.
```r
colnames(receiptBinary) <- c("ReceiptIndex", "ChocolateCake", "LemonCake", "CasinoCake", "OperaCake", "StrawberryCake", "TruffleCake", "ChocolateEclair", "CoffeeEclair", "VanillaEclair", "NapoleonCake", "AlmondTart", "ApplePie", "AppleTart", "ApricotTart", "BerryTart", "BlackberryTart", "BlueberryTart", "ChocolateTart", "CherryTart", "LemonTart", "PecanTart", "GanacheCookie", "GongolaisCookie", "RaspberryCookie", "LemonCookie", "ChocolateMeringue", "VanillaMeringue", "MarzipanCookie", "TuileCookie", "WalnutCookie", "AlmondCroissant", "AppleCroissant", "ApricotCroissant", "CheeseCroissant", "ChocolateCroissant", "ApricotDanish", "AppleDanish", "AlmondTwist", "AlmondBear Claw", "BlueberryDanish", "LemonLemonade", "RaspberryLemonade", "OrangeJuice", "GreenTea", "BottledWater", "HotCoffee", "ChocolateCoffee", "VanillaFrappuccino", "CherrySoda", "SingleEspresso")
```

Drop receipt column:
```r
receiptBinary <- receiptBinary[c(-1)]
```

### 3. 1000i.csv
Add headers to coumns in dataset.
```r
colnames(itemsTable) <- c("ReceiptIndex", "ItemQuantity", "ItemIndex")
```

## Finding Possible Insights
Load library required for plotting:
```r
library(ggplot2)
```

### 1. Top 10 Food Occurrences
Get top 10 food occurrences and plot them:
```r
food <- colnames(receiptBinary[1:40])

foodOccurrences <- data.frame(Food = food, Occurrences = as.numeric(colSums(receiptBinary[1:40])))

top10food <- foodOccurrences[order(foodOccurrences$Occurrences, decreasing = T),][1:10,]

ggplot(top10food, aes(x = reorder(top10food$Food, -top10food$Occurrences), y = top10food$Occurrences)) + 
  geom_bar(stat = "identity", colour = rainbow(10)) + 
  theme(axis.text.x = element_text(angle = 90, hjust = 1)) + 
  ggtitle("Top 10 Food Occurrences") +
  labs(x="Food Name",y="Food Occurrences")
```

### 2. Drink Occurrences
Get drink occurrences and plot them:
```r
drink <- colnames(receiptBinary[41:50])

drinkOccurrences <- data.frame(Drink = drink, Occurrences = as.numeric(colSums(receiptBinary[41:50])))

ggplot(drinkOccurrences, aes(x = reorder(drinkOccurrences$Drink, -drinkOccurrences$Occurrences), y = drinkOccurrences$Occurrences)) + 
  geom_bar(stat = "identity", colour = rainbow(10)) + 
  theme(axis.text.x = element_text(angle = 90, hjust = 1)) + 
  ggtitle("Top Drink Occurrences") +
  labs(x="Drink Name",y="Drink Occurrences")
```

### 3. Top 10 Food Quantity
Replace item index with item name:
```r
indexToName <- function(ItemIndex) {
  itemName = as.character(goods$ItemName[ItemIndex + 1]) # R is not zero-index based
  itemType = as.character(goods$ItemType[ItemIndex + 1])
  paste(itemName, itemType, sep="")
}
itemsTable['ItemName'] <- as.character(0)
itemsTable$ItemName <- sapply(itemsTable$ItemIndex, indexToName)
```

Get top 10 food quantity and plot them:
```r
foodQuantity <- data.frame(Food = food, Quantity = 0)
for (i in 1:nrow(foodQuantity)) {
  foodQuantity$Quantity[i] <- sum(itemsTable$ItemQuantity[itemsTable$ItemName == foodQuantity$Food[i]])
}

foodQuantity <- foodQuantity[order(foodQuantity$Quantity, decreasing = T),][1:10,]

ggplot(foodQuantity, aes(x = reorder(foodQuantity$Food, -foodQuantity$Quantity), y = foodQuantity$Quantity)) + 
  geom_bar(stat = "identity", colour = rainbow(10)) + 
  theme(axis.text.x = element_text(angle = 90, hjust = 1)) + 
  ggtitle("Top 10 Food Quantity") +
  labs(x="Food Name",y="Food Quantity")
```

### 4. Drink Quantity
Get drink quantity and plot them:
```r
drinkQuantity <- data.frame(Drink = drink, Quantity = 0)
for (i in 1:nrow(drinkQuantity)) {
  drinkQuantity$Quantity[i] <- sum(itemsTable$ItemQuantity[itemsTable$ItemName == drinkQuantity$Drink[i]])
}

ggplot(drinkQuantity, aes(x = reorder(drinkQuantity$Drink, -drinkQuantity$Quantity), y = drinkQuantity$Quantity)) + 
  geom_bar(stat = "identity", colour = rainbow(10)) + 
  theme(axis.text.x = element_text(angle = 90, hjust = 1)) + 
  ggtitle("Top Drink Quantity") +
  labs(x="Drink Name",y="Drink Quantity")
```

### 5. Top 10 Item Type
Add an item type column to goods.csv:
```r
indexToType <- function(ItemIndex) {
  goods$ItemType[ItemIndex + 1]
}
itemsTable['itemType'] <- as.character(0)
itemsTable$ItemType <- sapply(itemsTable$ItemIndex, indexToType)
```

Get top 10 item type sold and plot them:
```r
byType <- factor(goods$ItemType)
itemType <- data.frame(ItemType = unique(byType), ItemQuantity = 0)
for (i in 1:nrow(itemType)) {
  itemType$ItemQuantity[i] <- sum(itemsTable$ItemQuantity[itemsTable$ItemType == itemType$ItemType[i]])
}

top10Type <- itemType[order(itemType$ItemQuantity, decreasing = T),][1:10,]

ggplot(top10Type, aes(x = reorder(top10Type$ItemType, -top10Type$ItemQuantity), y = top10Type$ItemQuantity)) + 
  geom_bar(stat = "identity", colour = rainbow(10)) + 
  theme(axis.text.x = element_text(angle = 90, hjust = 1)) + 
  ggtitle("Top 10 Item Type") +
  labs(x="Item Type",y="Quantity Sold")
```

### 6. Top 10 Tart
Get top 10 tart and plot them:
```r
item <- colnames(receiptBinary)
item <- data.frame(ItemName = item, ItemQuantity = 0, ItemType = as.character(0), stringsAsFactors = F)
for (i in 1:nrow(item)){
  item$ItemQuantity[i] <- sum(itemsTable$ItemQuantity[itemsTable$ItemName == item$ItemName[i]])
  item$ItemType[i] <- itemsTable$ItemType[itemsTable$ItemName == item$ItemName[i]][1]
}

tart <- subset(item, ItemType == 'Tart', select = ItemName:ItemType)

top10Tart <- tart[order(tart$ItemQuantity, decreasing = T),][1:10,]

ggplot(top10Tart, aes(x = reorder(top10Tart$ItemName, -top10Tart$ItemQuantity), y = top10Tart$ItemQuantity)) + 
  geom_bar(stat = "identity", colour = rainbow(10)) + 
  theme(axis.text.x = element_text(angle = 90, hjust = 1)) + 
  ggtitle("Top 10 Tart Type") +
  labs(x="Tart Type",y="Quantity Sold")
```

## For Apriori to Work
```r
receiptBinary <- as.matrix(receiptBinary)
```

# 3. Rule Mining Process
We use Apriori algorithm (inside `arules` package) for all the rules.

Load library required for ARM:
```r
library(arules)
library(arulesViz)
```

## 1. Association rules that include all three combinations with minimum of 2 item sets
There are three combinations in a single receipt:

1. Receipt with only food

2. Receipt with only drink

3. Receipt with food and drink

```r
allRulesTrans <- as(receiptBinary, "transactions")

allRules <- apriori(allRulesTrans, parameter= list(minlen=2, target="rules", supp=0.02, conf=0.75))
inspect(allRules)
```

Sorted by lift:
```r
quality(allRules) <- round(quality(allRules), digits=2)
sortedAllRules <- sort(allRules,by="lift")
inspect(rules.sorted)
```

Remove redundant rules:
```r
subset.matrix <- is.subset(sortedAllRules, sortedAllRules)
subset.matrix[lower.tri(subset.matrix, diag=T)] <- NA
redundant <- colSums(subset.matrix, na.rm=T) >= 1
which(redundant)
rules.pruned <- sortedAllRules[!redundant]
inspect(rules.pruned)
```

Visualise the rules:
```r
plot(rules.pruned)
plot(rules.pruned, method="graph",interactive = TRUE)
plot(rules.pruned, method="grouped", interactive= TRUE)
```

## 2. Association rules with top food occurence (GongolaisCookie)
```r
gongolaisRulesTrans <- as(receiptBinary, "transactions")

gongolaisRules <- apriori(gongolaisRulesTrans, parameter= list(minlen=2, target="rules", supp=0.005, conf=0.02), appearance = list(default="rhs",lhs=c("GongolaisCookie")))
inspect(gongolaisRules)
```

Sorted by lift:
```r
quality(gongolaisRules) <- round(quality(gongolaisRules), digits=2)
sortedGongolaisRules <- sort(gongolaisRules,by="lift")
inspect(rules.sorted)
```

Remove redundant rules:
```r
subset.matrix <- is.subset(sortedGongolaisRules, sortedGongolaisRules)
subset.matrix[lower.tri(subset.matrix, diag=T)] <- NA
redundant <- colSums(subset.matrix, na.rm=T) >= 1
which(redundant)
rules.pruned <- sortedGongolaisRules[!redundant]
inspect(rules.pruned)
```

Visualise the Rules:
```r
plot(rules.pruned)
plot(rules.pruned, method="graph",interactive = TRUE)
plot(rules.pruned, method="grouped", interactive= TRUE)
```

## 3. Association rules with top food quantity (TuileCookie)
```r
tulieRulesTrans <- as(receiptBinary, "transactions")
tulieRules <- apriori(tulieRulesTrans, parameter= list(minlen=2, target="rules", supp=0.005, conf=0.02), appearance = list(default="rhs",lhs=c("TuileCookie")))
inspect(tulieRules)
```

Sorted by lift:
```r
quality(tulieRules) <- round(quality(tulieRules), digits=2)
sortedTulieRules <- sort(allRules,by="lift")
inspect(rules.sorted)
```

Remove redundant rules:
```r
subset.matrix <- is.subset(sortedTulieRules, sortedTulieRules)
subset.matrix[lower.tri(subset.matrix, diag=T)] <- NA
redundant <- colSums(subset.matrix, na.rm=T) >= 1
which(redundant)
rules.pruned <- sortedTulieRules[!redundant]
inspect(rules.pruned)
```

Visualise the Rules:
```r
plot(rules.pruned)
plot(rules.pruned, method="graph",interactive = TRUE)
plot(rules.pruned, method="grouped", interactive= TRUE)
```

## 4. Association rules with top drink occurrence/quantity (HotCoffee)
```r
hotCoffeeRulesTrans <- as(receiptBinary, "transactions")
hotCoffeeRules <- apriori(hotCoffeeRulesTrans, parameter= list(minlen=2, target="rules", supp=0.001, conf=0.02), appearance = list(default="rhs",lhs=c("HotCoffee")))
inspect(hotCoffee)
```

Sorted by lift:
```r
quality(hotCoffeeRules) <- round(quality(hotCoffeeRules), digits=2)
sortedHotCoffeeRules <- sort(allRules,by="lift")
inspect(rules.sorted)
```

## 5. Association rules using type of food and drinks with minimum of 2 item sets
```r
indexToType <- function(ItemIndex) {
  goods$ItemType[ItemIndex + 1]
}

receiptWithType <- sapply(receiptSparse, indexToType)
receiptWithType <- as.data.frame(receiptWithType)

typeRulesTrans <- as(receiptWithType, "transactions")

typeRules <- apriori(typeRulesTrans, parameter= list(minlen=2, target="rules",supp=0.02, conf=0.75))
inspect(typeRules)
```

Sorted by lift:
```r
quality(typeRules) <- round(quality(typeRules), digits=2)
sortedTypeRules <- sort(typeRules,by="lift")
inspect(rules.sorted)
```

Remove redundant rules:
```r
subset.matrix <- is.subset(sortedTypeRules, sortedTypeRules)
subset.matrix[lower.tri(subset.matrix, diag=T)] <- NA
redundant <- colSums(subset.matrix, na.rm=T) >= 1
which(redundant)
rules.pruned <- sortedTypeRules[!redundant]
inspect(rules.pruned)
```

Visualise the Rules:
```r
plot(rules.pruned)
plot(rules.pruned, method="graph",interactive = TRUE)
plot(rules.pruned, method="grouped", interactive= TRUE)
```

## 6. Association rules using the top item type sold (tart)
```r
tartRulesTrans <- as(receiptBinary, "transactions")
tartRules <- apriori(tartRulesTrans, parameter= list(minlen=2, target="rules",supp=0.02, conf=0.005), appearance = list(default = 'rhs', lhs = 'BlueberryTart'))
inspect(tartRules)
```

Sorted by lift:
```r
quality(tartRules) <- round(quality(tartRules), digits=2)
sortedTartRules <- sort(allRules,by="lift")
inspect(rules.sorted)
```

Remove redundant rules:
```r
subset.matrix <- is.subset(sortedTartRules, sortedTartRules)
subset.matrix[lower.tri(subset.matrix, diag=T)] <- NA
redundant <- colSums(subset.matrix, na.rm=T) >= 1
which(redundant)
rules.pruned <- sortedTartRules[!redundant]
inspect(rules.pruned)
```

Visualise the Rules:
```r
plot(rules.pruned)
plot(rules.pruned, method="graph",interactive = TRUE)
plot(rules.pruned, method="grouped", interactive= TRUE)
```

## 7. Association rules include only both food and drink
Create an empty logical isFoodAndDrink column:
```r
indexToName <- function(ItemIndex) {
  itemName = as.character(goods$ItemName[ItemIndex + 1]) # R is not zero-index based
  itemType = as.character(goods$ItemType[ItemIndex + 1])
  paste(itemName, itemType, sep="")
}
```

Replace item index to item name:
```r
receiptWithName <- sapply(receiptSparse, indexToName)
receiptWithName[receiptWithName == 'NANA'] <- NA
receiptWithName <- as.data.frame(receiptWithName)
receiptWithName['isFoodAndDrink'] <- as.character(0)
```

Function to determine category whether it is food or drink:
```r
whatType <- function(itemname) {
  as.character(goods$ItemCategory[itemname])
}
```

Determine whether a row contains both food and drink:
```r
for (r in 1:nrow(receiptWithName)) {
  food = FALSE
  drink = FALSE
  for (col in 1:(ncol(receiptWithName)-1)) {
    if (!is.na(receiptWithName[r, col])) {
      if (whatType(receiptWithName[r, col]) == "Food")
        food = TRUE
      else if (whatType(receiptWithName[r, col]) == "Drink")
        drink = TRUE  
    }
  }
  receiptWithName[r, ncol(receiptWithName)] <- food & drink
}
```

Get only rows that contains both food and drink:
```r
foodAndDrink <- subset(receiptWithName, isFoodAndDrink==TRUE, select=Item1:Item8)
foodAndDrink_trans <- as(foodAndDrink, "transactions")
```

Use Apriori to generate rules for food and drink:
```r
FDrules <- apriori(foodAndDrink_trans, parameter= list(minlen=1, target="rules",supp=0.02, conf=0.75))
inspect(FDrules)
```

Sorted by lift:
```r
quality(FDrules) <- round(quality(FDrules), digits=2)
sortedFDRules <- sort(FDrules,by="lift")
inspect(rules.sorted)
```

Remove redundant rules:
```r
subset.matrix <- is.subset(sortedFDRules, sortedFDRules)
subset.matrix[lower.tri(subset.matrix, diag=T)] <- NA
redundant <- colSums(subset.matrix, na.rm=T) >= 1
which(redundant)
rules.pruned <- sortedFDRules[!redundant]
inspect(rules.pruned)
```

Visualise the rules:
```r
plot(rules.pruned)
plot(rules.pruned, method="graph",interactive = TRUE)
plot(rules.pruned, method="grouped", interactive= TRUE)
```

# 4. Resulting Rules

# 5. Recommendations

