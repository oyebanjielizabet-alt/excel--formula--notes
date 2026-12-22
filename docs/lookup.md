#  lookup

- `=XLOOKUP(A2, Products!A:A,  Products!C:C, "Not found") finds a value in another table
-  `=VLOOKUP(A2, Price!A:C, 3, FALSE)` Looks up a value in the third colunm
-   `=INDEX (C:C, MATCH(A2, A:A, 0)` returns a value by row position
-   Wrap lookups in `IFERROR(...,0)handle missing matches
