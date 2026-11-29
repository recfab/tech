---
created: 2024-12-26T12:20:52-08:00
day: "[[2024-12-26]]"
title: GROUP_CONCAT (MySQL Function)
aliases: 
tags:
---
# `=default(this.title, this.file.name)`

- mult rows, same column
- show parent-child relationships when there is hierarchical structure
- argument is an expression
- default separator is comma

```mysql
mysql> SELECT student_name,
         GROUP_CONCAT(DISTINCT test_score
                      ORDER BY test_score DESC SEPARATOR ' ')
       FROM student
       GROUP BY student_name;
```

## References

- [MySQL GROUP\_CONCAT() function - w3resource](https://www.w3resource.com/mysql/aggregate-functions-and-grouping/aggregate-functions-and-grouping-group_concat.php)
- [MySQL \:\: MySQL 8.4 Reference Manual :\\: 14.19.1 Aggregate Function Descriptions § GROUP_CONCAT](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html#function_group-concat)