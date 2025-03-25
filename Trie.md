_Source: [Trie.cs](https://github.com/boiche/Data-structures/blob/master/DataStructures/Trees/Trie.cs)_

Stores collection of `string` in common-prefix tree-like structure

# Remarks
Trie acts as a specification of a tree that stores characters. Main purpose is to keep common prefixes of strings of all inserted entities. Each node holds information about the character it holds, its following characters and number of entities, that terminate at this node. <br/>
Trie supports the following operations
* Insert
* Find
* Remove

# void Trie.Insert(string value)
Insertion of a new `value` happens iteratively char by char. Using DFS we try to reach as far as possible among existing nodes. If node with no such following character exists, we add new children to the given node and keep going untill the last char is reached. Once at end of `value` the counter of terminating entities is incremented of the final node.

_NB: initial root is intutively left empty, since we need to define one common element for any string._

![TRIE](https://github.com/user-attachments/assets/8657739e-d1c6-4eb3-8569-97bc2eb68002)

# bool Trie.Find(string value)
Iteratively trying to reach each character of _value_. In case we find for each preceding character an existing node, the counter of terminating entities is decremented of the final node and return `true`. `False` otherwise.

# bool Trie.Remove(string value)
Trickier, because of many edge cases.

* `value` is entire common prefix of other entities ('some'/'somewhat')
* `value` shares common prefix with other entities ('finest'/'final')
* `value` has no common prefix with any other entity ('paw'/'saw')

Iterate through `value` to check whether input exists, while keep tracking of the final reached branch. If input exists, we need to know how many words terminate at the final to determine at which case we fall into. <br/>

If case 1: decrement the final node's counter for terminating entities <br/>
If case 2: remove uncommon suffix of `value` from the tree <br/>
If case 3: remove the first character from root <br/>