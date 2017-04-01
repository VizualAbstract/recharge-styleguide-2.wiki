# Styleguide v2
[View styleguide](http://54.67.20.20)

## Flex grid
[View examples](http://54.67.20.20/grid-system)

The flex grid is a 12-column layout system with rows and containers. It's purpose is to allow extensive control over the presentation of content. It can be defined at each break point, allowing optimization for mobile, tablet, desktop, and extra-wide displays.

![](http://54.67.20.20/static/docs/layouts__grid.png)

The grid system also supports data-attributes for features such as zero-padding layouts, reverse order and setting a maximum width.

### Columns
The structure of the column grid is based on 12 columns. Column are measured and controlled with class names. For example, in `.flex__md__6`, "md" refers to the break-point at which the column begins to adhere to measurements, while "6" represents the column span to calculate the measurement. Columns are grouped by layout rows.

| Base class  | Breakpoint  | Column span  |
|-------------|-------------|--------------|
| .flex__     | md__        | 6            |

### Layout rows

Each row can be made up of columns totaling a span of 12. For example, you can have 6 sets of 2-width columns in a row, or a single 8-width column together with a 4-width column. These column sets are grouped together with a `.flex__layout` container.

<table>
	<tr>
		<td>
			<p><strong>.flex__layout</strong></p>
			<table>
				<tr>
					<td>.flex__sm__6</td>
					<td>.flex__sm__2</td>
					<td>.flex__sm__4</td>
				</tr>
			</table>
		</td>
	</tr>
</table>

### Bringing it together

You can use as many `.flex__layout` containers as you want per page. They will stack on top of each other, but they must be contained by a single `.flex__container` wrapper.

![](http://54.67.20.20/static/docs/layouts__columns.png)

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
Not only can you mix and match columns within a row, but you can also nest rows within columns. Placing a `.flex__layout` row within a column will allow you to sub-divide the layout by an additional 12 columns.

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

Layouts are optimized at pre-defined breakpoints, optimized for mobile, tablet, desktop and extra-wide displays. They also include vertical-padding for spacing between navbar and footer.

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