# 4. Resulting Rules
## Reason for sorting by lift:
Lift not only measures the "sureness" a.k.a confidence, but measures the dependence between the antecedents and consequence in the rule. Therefore, it is more detailed especially when the confidence is the same. The larger the lift ratio, the significant the association between two.

## 1. Association rules that include all three combinations with minimum of 2 item sets
![All Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.1/allRulesResult.png)

## 2. Association rules with top food occurrence (GongolaisCookie)
![Gongolais Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.2/gongolaisRulesResult.png)

## 3. Association rules with top food quantity (TuileCookie)
![Tulie Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.3/tulieRulesResult.png)

## 4. Association rules with top drink occurrence/quantity (HotCoffee)
![Hot Coffee Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.4/hotCoffeeRulesResult.png)

## 5. Association rules using type of food and drinks with minimum of 2 item sets
![Type Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.5/typeRulesResult.png)

We are interested in finding what will the customer purchase next when a customer purchase .

We would only show rules 2-4. We ignore 1st rule because it has low support while we ignore the rest of rules because they have lower lift compared to rules 2-4.

## 6. Association rules using the top item type sold (tart)
![Tart Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.6/tartRulesResult.png)

We are interested in finding what will the customer purchase next when a customer purchase tart.

We would show all rules since all of them have high support indicating they have high chances of occurring together. Moreover, they have confidence near to 50%.

## 7. Association rules include only both food and drink
![FD Rules Result](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part2/Images/3.7/FDrulesResult.png)

We are interested in finding what will the customer purchase next when a customer purchase both food and drink. 

We would only show 1st rule since we discover the antecedent has both food and drink while the rest of rules' antecedents only have food. Moreover, the lift for 1st rule has a stark difference than the rest.

## 8. Association rules with specialized category of food and drinks 