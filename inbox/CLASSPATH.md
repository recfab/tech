---
created: 2025-09-05T10:52:13-07:00
day: "[[2025-09-05]]"
up: "[[Java]]"
tags:
  - envvars
---
# `CLASSPATH` 

- I do not grok this, but I think it's roughly akin to the GAC + AppContext from .NET.
- not defined on my system. Perhaps [[2025-07-02-apache-maven|Apache Maven]] or IntelliJ or something sets it automatically?
- akin to the Global Assembly Cache in that it defines where to import packages from
	- presumably defined similarly to the [[PATH]] envvar, with `:` separating the paths to search
- akin to the AppContext in that it's also a place you can read files from
	- unlike .NET which bundles resources into the assembly, Java stores resources on disk and provides an API to read them.
	- but different from AppContext in that AppContext is basically just the CWD while your app runs (which when debugging, is usually the `bin` folder, IIRC)