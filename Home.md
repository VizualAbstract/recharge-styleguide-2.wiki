# Styleguide v2
[View styleguide](http://54.67.20.20)

## Flex grid
* 12-columns
* fluid
* data-attributes

## Layouts

### Full-width
[View page](http://54.67.20.20/grid-system)
```html
<div class="flex__container">
	<div class="flex__layout">
		<div class="flex__full">
		</div>
	</div>
</div>
```
![](http://54.67.20.20/static/docs/layouts__full.png)

### Sidebar & Content
```html

<div class="flex__container">
	<div class="flex__layout">
		<div class="flex__sidebar">
		</div>
		<div class="flex__content">
		</div>
	</div>
</div>
```
![](http://54.67.20.20/static/docs/layouts__sidebar.png)

### Sidebar & Content - Reversed
```html
<div class="flex__container" flex-reverse="true">
	<div class="flex__layout">
		<div class="flex__sidebar">
		</div>
		<div class="flex__content">
		</div>
	</div>
</div>
```
![](http://54.67.20.20/static/docs/layouts__sidebar__reverse.png)