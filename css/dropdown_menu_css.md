[Live Example](http://dev.mrm.land/mikemrm/Cookbook/css/examples/dropdown_menu.html)

# Overview

Used to build a navigation menu with support for sub-menus.

# Additional Classes

<pre>
.nav > div > .sub		- Indicating the specified element is a sub menu.
.nav > div > a.selected	- Highlights a used link
</pre>

# Example

``` html
<div class="nav" style="min-width: 150px; display:inline-block;">
	<div>
		<a href="#">Level 1 Link</a>
	</div>
 	<div>
		<a href="#" class="selected">Level 1 Selected Link</a>
		<div>
			<a href="#">Level 2 Link</a>
			<div class="nav sub">
				<div>
					<a href="#" class="selected">Level 2 Selected Link</a>
					<div class="nav sub">
						<a href="#">Level 3 Link
						<a href="#" class="selected">Level 3 Selected Link</a>
					</div>
				</div>
			</div>
		</div>
	</div>
</div>
```
