# Python and Exam Pseudocode: Lists

Both count positions from **0**, and both use `=` for assignment. The pseudocode below follows the College Board's fall 2027 framework preview. Check it against the final exam reference sheet (spring 2027).

| Task | Python | Exam pseudocode |
|---|---|---|
| Make a list | `a = [4, 7, 9]` | `aList = [4, 7, 9]` |
| Read an element | `a[0]` → 4 | `aList[0]` |
| Overwrite an element | `a[1] = 10` | `aList[1] = 10` |
| Length | `len(a)` | `length(aList)` |
| Add to the end | `a.append(5)` | `aList.append(5)` |
| Insert at index j | `a.insert(j, 5)` | `aList.insert(j, 5)` |
| Remove at index j | `a.pop(j)` | `aList.remove(j)` |
| Visit each element | `for item in a:` | `for item in aList { … }` |

## Watch out: `remove`

| | Removes by | `a = [5, 7, 9]` then… | Result |
|---|---|---|---|
| Python `a.remove(7)` | **value** | removes the first 7 | `[5, 9]` |
| Python `a.pop(1)` | **index** | removes position 1 | `[5, 9]` |
| Pseudocode `aList.remove(1)` | **index** | removes position 1 | `[5, 9]` |
| Python `a.remove(1)` | **value** | looks for the value 1 | **error**: 1 isn't in the list |

## Valid indexes

For a list with `n` elements, valid indexes are **0 through n − 1**. Using `a[n]` causes an `IndexError` (a runtime error).
