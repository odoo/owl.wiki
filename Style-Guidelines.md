# Guidelines

You will find here a list of coding guidelines, useful to unify the look of your
Owl code. This is only a suggestion, but this is what we will try to follow for
Odoo code.

### Use directly `props` in your template

It is ok to read directly from `props` in a template.  It helps to understand
where a value come from:

```xml
<div><t t-if="props.someFlag">Hello</t></div>
```