# Cafeteria Data Set (made-up)

A week of lunch sales at a made-up school. The data has **problems on purpose**: find and fix them before you analyze it (Lesson 4.4, Day 1).

Copy the block below into a file named `cafeteria.csv`.

```
day,weather,item,sold,leftover
Mon,sunny,Pizza,62,8
Mon,sunny,salad,21,9
Mon,sunny,Tacos,48,2
Tue,rainy,pizza ,70,0
Tue,rainy,Salad,15,15
Tue,rainy,tacos,51,4
Wed,sunny,Pizza,58,12
Wed,sunny,Salad,,10
Wed,sunny,Tacos,44,6
Thu,rainy,Pizza,74,1
Thu,rainy,Salad,12,18
Thu,rainy,Tacos,-5,3
Fri,sunny,Pizza,65,5
Fri,sunny,Salad,25,5
Fri,sunny,Tacos,55,0
```

## Problems to find

There are at least four kinds. Can you find them all?

- inconsistent capitalization
- extra spaces
- a missing value
- an impossible value

## Starter code

```python
import csv

rows = []
with open("cafeteria.csv") as f:
    for row in csv.DictReader(f):
        rows.append(row)

print(len(rows), "rows")
print(rows[0])
```

## Metadata (Lesson 4.4, Day 3)

Made-up metadata for 10 photos on Sam's phone:

| Photo | Date and time | Location (rounded) | Device |
|---|---|---|---|
| 1 | Mon 7:42 AM | Maple Heights | Phone A |
| 2 | Mon 3:15 PM | Lincoln High area | Phone A |
| 3 | Tue 7:40 AM | Maple Heights | Phone A |
| 4 | Tue 5:30 PM | Riverside Park | Phone A |
| 5 | Wed 7:45 AM | Maple Heights | Phone A |
| 6 | Wed 3:20 PM | Lincoln High area | Phone A |
| 7 | Thu 5:35 PM | Riverside Park | Phone A |
| 8 | Sat 11:00 AM | Downtown | Phone A |
| 9 | Sat 11:05 AM | Downtown | Phone A |
| 10 | Sun 9:00 AM | Maple Heights | Phone A |

What can someone learn about Sam's routine from this metadata alone, without seeing a single photo?
