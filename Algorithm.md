Weighted shuffle:
Randomly shuffles a list, but with elements with a higher weight having more liklihood of being at the front of the new shuffle.  


Idea: 
Why don't I just add up all the values and get a composite score that way.  To make it more sophisiticated, I can multiply the value of a particular criteria by a weight before adding them all together.  Each weight could be selected by weigh heavy, medium, light.

Next... how do I match them to tables?

One possible way is to sort them ascending by score.  Then do a l and r pointer and converge to the center, popping off greatest and smallest elements in each iteration and setting them at a table together. 