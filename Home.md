Welcome to the e3fraud wiki!

The e3fraud tool takes as input e3value models exported as .RDF files. I've also uploaded JPEGs as well as RDFs of the two telco scenarios in TREsPASS as samples (e3value models folder). 

The e3fraud tool generates all possible ways in which the e3value model given as input can go wrong: payments might not take place, hidden payments might occur and actors can collude. 
It also ranks these models based on loss for a particular actor (the actor whose perspective we take) and on the delta in profit of the other actors in the model when compared to the e3value model given as input. The higher the loss for the main actor, and the higher the gain difference for any other actor the higher the rank of the model.
The tools shows the generated models as a list of textual descriptions of the form:
- Payment X does not take place. 
- There is a hidden payment between User A and User B. 
- User A and User C are colluding.
and can also display charts showing the profitability for each actor in these generated models. 


If you wish to create your own e3value models to use as input for the e3fraud tool, you can do that using the  e3value toolkit.jar found here: http://e3value.few.vu.nl/