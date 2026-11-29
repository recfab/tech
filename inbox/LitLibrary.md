---
title: Lit
website: https://lit.dev/
---
## Data binding syntax

### Basic attributes

The basic syntax is to use an attribute without any prefix.
Use this when the value can be serialized in a straightforward way.

```
<my-element
	foo="${this.foo}"
>
</my-element>
```

### Attributes with complex values

When the value is a complex object (e.g. containing circular references, or many sub properties), prefix the attribute with a dot.
This will tell Lit to do the databinding in JavaScript.

```
<my-element
	.foo="${this.foo}"
>
</my-element>
```

### Boolean attributes

When databinding to a boolean attribute, prefix with a question mark. 
This tells lit to set the attribute when truthy, and remove the attribute when falsy

```
<my-element
	?disabled="${this.disabled}"
>
</my-element>
```

### Event handlers

When databinding an event handler, prefix with an At-sign

```
<my-element
	@some-event="${e => someHandler(e)}"
>
</my-element>
```