[Live Example](http://dev.mrm.land/mikemrm/Cookbook/javascript/examples/formatNumber.html)

# Overview

Takes a string of digits and will format it.

# Parameters

<pre>
Input   - Input string.
Format  - Format to use. <b>Default (###) ###-####</b>
</pre>

# Limitation

The format string cannot contain a static number, as it will catch that number as user input.

# Examples

### Input

``` javascript
phone_format('5556765263');
```

### Output

```
(555) 676-5263
```

---
### Input

``` javascript
phone_format('15556765263', '+# (###) ###-####');
```

### Output

```
+1 (555) 676-5263
```

---
### Input

``` javascript
phone_format('15556765263', '(##) ## #### ####');
```

### Output

```
(44) 55 5676 5263
```