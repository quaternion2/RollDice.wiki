RollDice is a dice rolling program for role playing games.

It works by taking a command line argument such as: 1d6 (role a 6 sided die)

It was created to address issues with another dice roller which was limited in its order of operations. This dice roller allows you to multiply, divide, subtract, and add to the values in any order as well it allows for the concept of _advantage_ and _disadvantage_(rolling two dice and keeping the higher or lower value) using the list operators **h** and **l** (**h** is for _high_, and keeps a specified number of high values, **l** is for _low_ and keeps a specified number of low values). 

Math operators: * / + -

Group using round parenthesis ()

Dice operator: **d** which is used as _x_**d**_y_ where _x_ is the number of die roles and _y_ is the number of faces.

**List operators**: h, l, and r. **h** and **l** operators are used to to keep a certain number of high or low values. Example: 2d20l1 will return the lower of the two rolls. 2d20h1 will keep the higher the two roles. 3d20l2 will keep the lowest two values. The list operators can only be used after a dice operator; _3d6_ for instance. This is because the dice operator returns a list, the list operators act on this list while the basic math operators such as *,/,+,- can only operate on a single value so the list is summed before these operators are applied. The **r** operator is used to re-roll values under a certain threshold: 6d6r1 will roll six six-sided dice and then reroll all values of 1, keeping the new values even if they are also 1. 6d6r2 will reroll all values of 1 or 2. Just for complete illumination 6d6r6 would be useless as it would re-roll all the values and provide no statistical advantage over 6d6 alone.
