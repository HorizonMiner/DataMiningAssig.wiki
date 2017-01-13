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

# 3. Rule Mining Process

# 4. Resulting Rules

# 5. Recommendations

