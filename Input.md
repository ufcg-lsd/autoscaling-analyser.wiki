Input files are supposed to be stored storing on the ``/data`` directory.
The file has to be in csv format and is composed of two columns: Cores and timestamp.
Every line of the Cores column is filled with floating numbers,
representing the amount of cores used by a given application in each timestamp.
The timestamp unit is milliseconds.

| timestamp   | Cores     |
|:------------|:----------| 
| 1617228000  | 12.22     | 
| 1617228060  | 10.10     |   
| 1617228120  | 8.64      |    
| ...         | ...       |
