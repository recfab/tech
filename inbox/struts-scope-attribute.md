---
created: 2024-07-23T16:47:57-07:00
title: "'scope' attribute (Apache Struts)"
tags: 
aliases: 
url: https://struts.apache.org/index.html
up: "[[ApacheStruts]]"
---
- https://web.archive.org/web/20100215014434/http://www.jajakarta.org/struts/struts1.2/documentation/ja/target/userGuide/building_model.html#javabeans
- legal values
	- `page` (default)
		- current .jsp page
	- `request`
		- current .jsp
		- any page or servlet that is included by the current page
		- any page or servlet that is forwarded to by the current page
		- Can use `request.setAttribute` to set it and it will be available in any executed pages
	- `session`
		- pages or servlets that participate in a user session
	- `application`
		- all pages or servlets that are part of the app
