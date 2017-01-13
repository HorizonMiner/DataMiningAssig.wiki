# 4. Resulting Rules
## Reason for sorting by lift:
Lift not only measures the "sureness" a.k.a confidence, but measures the dependence between the antecedents and consequence in the rule. Therefore, it is more detailed especially when the confidence is the same. The larger the lift ratio, the significant the association between two.

## 1. Association rules that include all three combinations with minimum of 2 item sets
Result:

![All Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.1/allRulesResult.png)

Scatter:

![All Rules Scatter](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.1/allRulesScatter.png)

Graph:

![All Rules Graph](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.1/allRulesGraph.png)

Grouped:

![All Rules Grouped](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.1/allRulesGrouped.png)
We are interested in finding the relationship between all items.

We would only show rules 1-6 because of the relatively high confidence and lift.

## 2. Association rules with top food occurrence (GongolaisCookie)
Result:

![Gongolais Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.2/gongolaisRulesResult.png)

Scatter:

![Gongolais Rules Scatter] (https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.2/gongolaisRulesScatter.png)

Graph:

![Gongolais Rules Graph](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.2/gongolaisRulesGraph.png)

We are interested in finding what will the customer purchase next when a customer purchase Gongolais Cookie.

We would only show the 1st rule because its confidence is larger than 50% and its support, confidence and lift are significantly different than the rest.

## 3. Association rules with top food quantity (TuileCookie)
Result:

![Tulie Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.3/tulieRulesResult.png)

Scatter:

![Tuile Rules Scatter](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.3/tulieRulesScatter.png)

Graph:

![Tulie Rules Graph](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.3/tulieRulesGraph.png)

We are interested in finding what will the customer purchase next when a customer purchase Tulie Cookie.

We would only show the 1st rule because its confidence is larger than 50% and its support, confidence and lift are significantly different than the rest.

## 4. Association rules with top drink occurrence/quantity (HotCoffee)
Result:

![Hot Coffee Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.4/hotCoffeeRulesResult.png)

Scatter:

![Hot Coffee Rules Scatter](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.4/hotCoffeeRulesScatter.png)

Graph:

![Hot Coffee Rules Graph](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.4/hotCoffeeRulesGraph.png)

We are interested in finding what will the customer purchase next when a customer purchase Hot Coffee.

We would show only first three rules since they have high support, similar lift and lift bigger than 1. Their confidence is low because the occurrences of Hot Coffee sold is very high (close to 10%).

## 5. Association rules using type of food and drinks with minimum of 2 item sets
Result:

![Type Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.5/typeRulesResult.png)

Scatter:

![Type Rules Scatter](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.5/typeRulesScatter.png)

Graph:

![Type Rules Graph](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.5/typeRulesGraph.png)

Grouped:

![Type Rules Grouped](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.5/typeRulesGrouped.png)

We are interested in finding what will the customer purchase next when a customer purchase certain types of food or drink.

We would only show rules 2-4. We ignore 1st rule because it has low support while we ignore the rest of rules because they have lower lift compared to rules 2-4.

## 6. Association rules using the top item type sold (tart)
Result:

![Tart Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.6/tartRulesResult.png)

Scatter:

![Tart Rules Scatter](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.6/tartRulesScatter.png)

Graph:

![Tart Rules Graph](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.6/tartRulesGraph.png)

We are interested in finding what will the customer purchase next when a customer purchase tart.

We would show all rules since all of them have high support indicating they have high chances of occurring together. Moreover, they have confidence near to 50%.

## 7. Association rules include only both food and drink
Result:

![FD Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.7/FDrulesResult.png)

Scatter:

![FD Rules Scatter](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.7/FDrulesScatter.png)

Graph:

![FD Rules Graph](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.7/FDrulesGraph.png)

Grouped:

![FD Rules Grouped](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.7/FDrulesGrouped.png)

We are interested in finding what will the customer purchase next when a customer purchase both food and drink. 

We would only show 1st rule since we discover the antecedent has both food and drink while the rest of rules' antecedents only have food. Moreover, the lift for 1st rule has a stark difference than the rest.

## 8. Association rules with specialized category of food and drinks 