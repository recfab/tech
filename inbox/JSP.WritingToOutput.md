---
title: Writing to the response in JSP
tags:
up: "[[JSP|Jakarta Server Pages]]"
---
- We use an older version of JSP/Servlet that doesn't support [[JSP.ExpressionLanguage]] outside of specific attributes of specific tags
- `<c:out value="${...}"/>`
	- part of the core taglib
	- probably what you want most of the time
	- has built in support for null handling escaping xml
- `<zl:write/>`
	- part of [[zoomlane|Zoomlane]]
	- See [Site App Frontend Component Library § zl:write](https://clinical-research-io.atlassian.net/wiki/spaces/FG/pages/532905985/Site+App+Frontend+Component+Library#zl%3Awrite) for documentation
	- use when you need more complex logic than `c:out`
- `<zl:replaceBean/>`
	- enables a very limited form of [[JSP.ExpressionLanguage]] outside of specific attributes/tags
	- kind of brittle and generally not what you want. 
	- okay to leave in place when code already uses it, but probably shouldn't use it for new code
## References

- [My Stackoverflow Teams answer](https://stackoverflowteams.com/c/clinicalresearchio/a/739/62)