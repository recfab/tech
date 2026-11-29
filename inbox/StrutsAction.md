---
up: "[[ApacheStruts]]"
---
Actions are roughly equivalent to controllers in the MVC pattern.
They are classes that derive from `org.apache.struts.action.Action`.
Urls are mapped to Actions via [[StrutsConfigXml]]

We don't derive from this directly in [[site-app]].

- [[zoomlane]] defines a baseclass `com.zoomlane.struts.action.BaseAction`
- [[site-app]] defines a baseclass of that, `io.clinicalresearch.action.BaseAction`
- Several areas of [[site-app]] define their own baseclass with custom behavior

Override the `process` method to actually do the work.