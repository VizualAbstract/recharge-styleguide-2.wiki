# Styleguide v2

[Branch](https://github.com/SocalProofit/styleguide/tree/v2) | [View styleguide](http://rechargepayments.com/styleguide/v2)

## Flex grid
[View examples](http://rechargepayments.com/styleguide/v2/grid-system.php)

The flex grid is a 12-column layout system with rows and containers. It's purpose is to allow extensive control over the presentation of content. It can be defined at each break point, allowing it to be optimized for mobile, tablet, desktop, and extra-wide displays.

![](http://rechargepayments.com/styleguide/v2/static/docs/layouts__grid.png)

The grid system also supports data attributes for features such as removing padding, reversing column order and setting a maximum width.

### Columns
Allowing a maximum of 12 columns per row, each column is measured and controlled with class names. For example, in `.flex__md__6`, "md" refers to the break-point at which the column begins to adhere to measurements, while "6" represents the column span to calculate the measurement.

| Base class  | Breakpoint  | Column span  |
|-------------|-------------|--------------|
| .flex__     | md__        | 6            |

### Layout rows

 Columns are grouped by layout rows. Each row can be made up of columns totaling a span of 12. For example, you can have 6 sets of 2-span columns in a row, or a single 8-span column together with a 4-span column. These column sets are grouped together with a `.flex__layout` container.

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

### The container

You can use as many `.flex__layout` containers as you want per page. They will stack on top of each other, but they must be contained by a single `.flex__container` wrapper.

| .flex__container                                          |
|-----------------------------------------------------------|
| ![](http://rechargepayments.com/styleguide/v2/static/docs/layouts__columns.png)  |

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

![](http://rechargepayments.com/styleguide/v2/static/docs/layouts__nested.png)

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
[View examples](http://rechargepayments.com/styleguide/v2/grid-system.php)

Layouts provide a standardized foundation. They're address our most common structural requirements: a full-width layout and a sidebar + content layout. These can be modified with attributes to restrict width, remove horizontal padding, or reverse the column order.

Layouts are optimized at pre-defined breakpoints for mobile, tablet, desktop and extra-wide displays. They also include vertical-padding for spacing between navbar and footer.

### Full-width
This will be your go-to layout for nearly all pages. Excellent candidates include settings pages, most lists and full-page forms.

![](http://rechargepayments.com/styleguide/v2/static/docs/layouts__full.png)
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
Very rarely will this be used, but it's here when needed.

![](http://rechargepayments.com/styleguide/v2/static/docs/layouts__sidebar.png)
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
Adding `flex-reverse="true"` to the `.flex__container` element will flip the order of the columns. This can also be used on custom, flex grid-based layouts.

![](http://rechargepayments.com/styleguide/v2/static/docs/layouts__sidebar__reverse.png)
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