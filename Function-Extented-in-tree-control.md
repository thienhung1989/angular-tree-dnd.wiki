Function Extented in attribute 'tree-control':
#[[Init Tree Control]]
`<tree-table tree-control="my_tree"></tree-table>`
***
###[[expand_all]]
Expand all branch.

**Example:**
```js 
my_tree.expand_all()
```
***

###[[collapse_all]]
Collapseall branch.

**Example:**
```js 
my_tree.collapse_all()
```
***
###[[select_first_branch]]
Select First Branch

**Example:**
```js 
var b = my_tree.select_first_branch();
```
***
###[[select_branch]]
Select Branch by 'branch'

**Example:**
```js 
var _first = my_tree.select_first_branch();
var b = my_tree.select_branch(_first);
```
***

###[[add_branch]] add_branch(parent, branch, index)
Add 'branch' into 'parent' at 'index'.

**Example: Add new branch into first branch**
```js 
var _first = my_tree.select_first_branch();
var _new_branch = {'id': 1, 'name': 'new_branch'};
 my_tree.add_branch(_first, _new_branch, 0);
```
***
    
   
    my_tree.add_root_branch(new_branch);
    my_tree.remove_branch(branch);
    my_tree.expand_branch(branch);
    my_tree.collapse_branch(branch);
    my_tree.get_selected_branch();
    my_tree.get_first_child(branch);
    my_tree.get_children(branch);
    my_tree.get_first_branch();
    my_tree.get_next_branch(branch);
    my_tree.get_prev_branch(branch);
    my_tree.get_parent_branch(branch);
    my_tree.get_siblings(branch);
    my_tree.get_next_sibling(branch);
    my_tree.get_prev_sibling(branch);
    my_tree.get_closest_ancestor_next_sibling(branch);
    my_tree.select_next_branch(branch);
    my_tree.select_prev_branch(branch);
    my_tree.select_next_sibling(branch);
    my_tree.select_prev_sibling(branch);
    my_tree.select_parent_branch(branch);
    my_tree.last_descendant(branch);