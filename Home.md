# Styleguide v2
[View styleguide](http://54.67.20.20)

## Flex grid
* 12-columns
* fluid
* data-attributes

## Layouts
[View examples](http://54.67.20.20/grid-system)

Layouts provide a simpler, copy-paste approach to building page foundations. They address the most frequently-required layouts in the app: a full-width layout and a side-bar + content layout. These can be modified with attributes to restrict width, remove horizontal padding, or reverse the column order.

Layouts have also been optimized for our pre-defined breakpoints, including: mobile, tablet, desktop and extra-wide displays

### Full-width
This will be your go-to layout for nearly all templates. All settings pages, most lists and full-page forms

![](http://54.67.20.20/static/docs/layouts__full.png)
```html
<div class="flex__container">
	<div class="flex__layout">
		<div class="flex__full">
			<!-- page content -->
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
			<!-- page sidebar -->
		</div>
		<div class="flex__content">
			<!-- page content -->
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
			<!-- page sidebar -->
		</div>
		<div class="flex__content">
			<!-- page content -->
		</div>
	</div>
</div>
```