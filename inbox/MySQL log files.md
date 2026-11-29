# MySQL logs

In addition to the kube logs, which come from stdout, there are several log files to be aware of. These are set by [annotations.go](https://git.hubteam.com/HubSpotProtected/vitess-internal/blob/master/go/operator/pkg/keyspaceshard/k8sutil/annotations.go)

- `/vt/tablet/logs/error.log`
	- [MySQL \:\: MySQL 8.0 Reference Manual \:\: 5.4.2.1 Error Log Configuration](https://dev.mysql.com/doc/refman/8.0/en/error-log-configuration.html)
	- sysvar: `--log-error`
- `/vt/tablet/logs/general.log`
	- [MySQL \:\: MySQL 8.0 Reference Manual \:\: 5.4.3 The General Query Log](https://dev.mysql.com/doc/refman/8.0/en/query-log.html)
	- sysvar:  `--general_log_file=file_name` 
- `/vt/tablet/logs/slow.log`
	- [MySQL \:\: MySQL 8.0 Reference Manual \:\: 5.4.5 The Slow Query Log](https://dev.mysql.com/doc/refman/8.0/en/slow-query-log.html)
	- sysvar: `--slow_query_log_file=file_name`