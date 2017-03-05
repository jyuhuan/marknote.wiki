## Choice of Database

We avoid NoSQL databases such as MongoDB because of the DAG structure of the tags. 

## Tables

### Notes

| id | title   | body        | date_created | date_due   | not_done |
|----|---------|-------------|--------------|------------|----------|
| 1  | Title 1 | Body text 1 | 1488666301   | 1488669812 | 1        |
| 2  | Title 2 | Body text 2 | 1488692458   | 1488692987 | 1        |
| 3  | Title 3 | Body text 3 | 1488692432   | 1488692462 | 0        |

### Tags

| id | name     |
|----|----------|
| 1  | life     |
| 2  | work     |
| 3  | readings |

### Taggins

| note_id | tag_id |
|---------|--------|
| 1       | 2      |
| 2       | 1      |
| 2       | 3      |

### Tag DAG

| tag_id | child |
|--------|-------|
| 1      | 1     |
| 1      | 2     |
| 2      | 2     |