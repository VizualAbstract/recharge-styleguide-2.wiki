# Styleguide v2
[View styleguide](http://54.67.20.20)

## Flex grid
[View examples](http://54.67.20.20/grid-system)
* 12-columns
* fluid
* data-attributes

### Columns
The layout is based on 12-columns and can be mixed and matched accordingly. Each column class begins with `.flex__`, then the minimum-width at which it adheres to its structure. In this case, `xs__`, followed by the column-width it flex to `1`.

![](http://54.67.20.20/static/docs/layouts__grid.png)
```html
<div class="flex__container">
	<div class="flex__layout">
		<div class="flex__xs__1">...</div>
		<div class="flex__xs__1">...</div>
		<div class="flex__xs__1">...</div>
		<div class="flex__xs__1">...</div>
		<div class="flex__xs__1">...</div>
		<div class="flex__xs__1">...</div>
		<div class="flex__xs__1">...</div>
		<div class="flex__xs__1">...</div>
		<div class="flex__xs__1">...</div>
		<div class="flex__xs__1">...</div>
		<div class="flex__xs__1">...</div>
		<div class="flex__xs__1">...</div>
	</div>
	<div class="flex__layout">
		<div class="flex__xs__2">...</div>
		<div class="flex__xs__2">...</div>
		<div class="flex__xs__2">...</div>
		<div class="flex__xs__2">...</div>
		<div class="flex__xs__2">...</div>
		<div class="flex__xs__2">...</div>
	</div>
	<div class="flex__layout">
		<div class="flex__xs__8">...</div>
		<div class="flex__xs__4">...</div>
	</div>
	<div class="flex__layout">
		<div class="flex__xs__4">...</div>
		<div class="flex__xs__4">...</div>
		<div class="flex__xs__4">...</div>
	</div>
	<div class="flex__layout">
		<div class="flex__xs__6">...</div>
		<div class="flex__xs__6">...</div>
	</div>
</div>
```
### Nested columns

![](http://54.67.20.20/static/docs/layouts__nested.png)
```html
<div class="flex__container flex--visible">
	<div class="flex__layout">
		<div class="flex__xs__4">
			...
		</div>
		<div class="flex__xs__8">
			<div class="flex__layout">
				<div class="flex__xs__4">...</div>
				<div class="flex__xs__4">...</div>
				<div class="flex__xs__4">...</div>
			</div>
			<div class="flex__layout">
				<div class="flex__xs__4">...</div>
				<div class="flex__xs__8">
					<div class="flex__layout">
						<div class="flex__xs__2">...</div>
						<div class="flex__xs__8">...</div>
						<div class="flex__xs__2">...</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</div>
```


## Layouts
[View examples](http://54.67.20.20/grid-system)

Layouts provide a simpler, standardized foundation. They're provided for our most common page layouts: a full-width layout and a sidebar + content layout. These can be modified with attributes to restrict width, remove horizontal padding, or reverse the column order.

Layouts are optimized at pre-defined breakpoints, optimized for mobile, tablet, desktop and extra-wide displays.

### Full-width
This will be your go-to layout for nearly all templates. All settings pages, most lists and full-page forms

![](http://54.67.20.20/static/docs/layouts__full.png)
```html
<div class="flex__container">
	<div class="flex__layout">
		<div class="flex__full">
			...
		</div>
	</div>
</div>
```

### Sidebar + Content
Very rarely will this be used, but it's here when needed

![](http://54.67.20.20/static/docs/layouts__sidebar.png)
```html
<div class="flex__container">
	<div class="flex__layout">
		<div class="flex__sidebar">
			...
		</div>
		<div class="flex__content">
			...
		</div>
	</div>
</div>
```

### Sidebar + Content (Reversed)
Adding `flex-reverse="true"` to the `.flex__container` element will flip the order of the columns. This can also be used on custom, flex grid-based layouts

![](http://54.67.20.20/static/docs/layouts__sidebar__reverse.png)
```html
<div class="flex__container" flex-reverse="true">
	<div class="flex__layout">
		<div class="flex__sidebar">
			...
		</div>
		<div class="flex__content">
			...
		</div>
	</div>
</div>
```