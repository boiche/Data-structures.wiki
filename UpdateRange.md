_Source: [RangeUpdater.cs](https://github.com/boiche/Data-structures/blob/master/Algorithms/Other/CollectionExtensions/RangeUpdater.cs)_

Updates range of values by either adding or substracting value

## Remarks
Time complexity: O(n)<br/>
Space: O(n)

Uses difference array (DA) to keep track of differences of each adjacent elements in source. Initialises the DA following the rule:<br/>
_**DA[0] = source[0]<br/>**_
_**DA[i] = source[i] - source[i - 1];<br/>**_
_**DA[n + 1] = 0<br/>**_

i.e. source = [2, 5, 9]<br/>
DA[0] = source[0] = 2<br/>
DA[1] = source[1] - source[0] = 3<br/>
DA[2] = source[2] - source[1] = 4<br/>
DA[3] = 0

DA = [2, 3, 4, 0]<br/>
***

Based on differences of adjacent elements in source, we can with single operation to apply range update by altering the differences. According to the given update operation _(addition, substraction)_ we change the edges of the given range with _value_. Thus we will have the updated source via its updated aggregate form (updated differences).

i.e. DA = [2, 3, 4, 0], start = 0, end = 1, value = 5, operation = Addition

DA[start] += value = 7<br/>
DA[end + 1] -= value = -1<br/>

DA = [7, 3, -1, 0]<br/>
***

In order to recreate the updated source, we need to recalculate the source with the new differences.

i.e. source = [2, 5, 9] DA = [7, 3, -1, 0]

source[0] = DA[0] = 7<br/>
source[1] = DA[1] + source[0] = 10<br/>
source[2] = DA[2] + source[1] = 9<br/>

source = [7, 10, 9]<br/>
***
