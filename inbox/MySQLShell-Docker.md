---
repository: https://git.hubteam.com/HubSpot/MySQLShell-Docker
---
# MySQL Shell (Docker)

Manual: [A.1 mysqlsh — The MySQL Shell](https://dev.mysql.com/doc/mysql-shell/8.0/en/mysqlsh.html)

can install with `dnf install percona-mysql-shell` on CentOS 8.0 based containers. Same for the mysql container of a MySQL 8.0 keyspace. However, this did not work on the mysql container of a 5.7 keyspace. 

Primary thing I've seen it used for so far is the upgrade checker job, `mysqlsh -- util check-for-server-upgrade`