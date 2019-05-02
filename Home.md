Welcome to the bingo wiki!

MariaDB [bingo_app]> SHOW COLUMNS FROM ｀users｀;
+-------+-------------+------+-----+---------+----------------+
| Field | Type        | Null | Key | Default | Extra          |
+-------+-------------+------+-----+---------+----------------+
| id    | int(11)     | NO   | PRI | NULL    | auto_increment |
| name  | varchar(20) | YES  |     | NULL    |                |
| num1  | int(11)     | YES  |     | NULL    |                |
| num2  | int(11)     | YES  |     | NULL    |                |
| num3  | int(11)     | YES  |     | NULL    |                |
| num4  | int(11)     | YES  |     | NULL    |                |
| num5  | int(11)     | YES  |     | NULL    |                |
| rank  | int(11)     | YES  |     | NULL    |                |
+-------+-------------+------+-----+---------+----------------+

MariaDB [bingo_app]> SHOW COLUMNS FROM ｀numbers｀;
+--------+---------+------+-----+---------+----------------+
| Field  | Type    | Null | Key | Default | Extra          |
+--------+---------+------+-----+---------+----------------+
| id     | int(11) | NO   | PRI | NULL    | auto_increment |
| number | int(11) | YES  |     | NULL    |                |
+--------+---------+------+-----+---------+----------------+
2 rows in set (0.002 sec)

MariaDB [bingo_app]> SHOW COLUMNS FROM ｀bingorank｀;
+-------+-------------+------+-----+---------+----------------+
| Field | Type        | Null | Key | Default | Extra          |
+-------+-------------+------+-----+---------+----------------+
| id    | int(11)     | NO   | PRI | NULL    | auto_increment |
| name  | varchar(20) | YES  |     | NULL    |                |
| rank  | int(11)     | YES  |     | NULL    |                |
+-------+-------------+------+-----+---------+----------------+
3 rows in set (0.002 sec)