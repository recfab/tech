---
created: "2024-10-11T11:47:17-07:00"
day: "[[2024-10-11]]"
---

# Python Poetry

- A project manager for [[Python]]
- [[uv]] is the new hotness in this space
- Configuration ([docs](https://python-poetry.org/docs/configuration/))
	- `virtualenvs.in-project`
		- if `true`, will use `.venv`
		- else will use `virtualenvs.path`
	- `installer.no-binary` ([docs](https://python-poetry.org/docs/configuration/#installerno-binary))
		- recommend setting at `--local` level
		- recommend using [[POETRY_INSTALLER_NO_BINARY]] in CI or Container environment