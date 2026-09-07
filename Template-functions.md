Template functions are used within the back-end of a GetSimple installation. The source code is in `admin/inc/template_functions.php`.

You can replace current template functions with your own or create new ones by placing a new `functions.php` file in your templates folder:

<img width="401" alt="image" src="https://github.com/user-attachments/assets/a31f48f0-0923-4c26-b974-b2a08931aeb0" />

If the `functions.php` file exists within the template folder, this is automatically loaded with the theme.

For example, you wish to have a custom navigation menu in your theme, add the following to your `functions.php` file:

```php
<?php

function build_my_menu($parentId, $menuTree, $currentpage, $classPrefix, $isSubmenu = false, $disableParentLinks = false) {
	if (!isset($menuTree[$parentId])) {
		return '';
	}

	$menu = $isSubmenu ? "\n<ul class=\" subMenu \">\n" : ""; 
	foreach ($menuTree[$parentId] as $page) {
		$url_nav = $page['url'];
		$classes = !empty($page['parent']) ? $classPrefix . $page['parent'] . " " : "";
		$classes .= $classPrefix . $url_nav;
		
		// Check if the current page has sub-pages
		$hasSubmenu = isset($menuTree[$url_nav]);
		if ($hasSubmenu) {
			$classes .= " wSub "; // Add the "with-sub-pages" class to <li>
		}

		// Add a class for <li> elements within a submenu
		if ($isSubmenu) {
			$classes .= " subItem "; // Add the "submenu-item" class to <li>
		} else {
			// Add a class for first-level <li> items
			$classes .= " topL "; // Add the "top-level" class to <li>
		}

		if ($currentpage == $url_nav) {
			$classes .= " current active "; // Add the "current active" class to <li>
		}

		$menuText = !empty($page['menu']) ? $page['menu'] : (!empty($page['title']) ? $page['title'] : $url_nav);
		$pageTitle = !empty($page['title']) ? $page['title'] : $page['menu'];
		
		// Add classes to the <a> element
		$linkClasses = [];
		if (!$isSubmenu) {
			$linkClasses[] = " topL-a "; // Add class to top-level <a>
		}
		if ($hasSubmenu) {
			$linkClasses[] = " wSub-a "; // Add class to <a> with submenus
		}
		if ($isSubmenu) {
			$linkClasses[] = " subItem-a "; // Add class to submenu <a>
		}
		if ($currentpage == $url_nav) {
			$linkClasses[] = " cur-act-a "; // Add class to active <a>
		}

		// Determine if this link should be disabled (parent with children and setting is enabled)
		$isDisabledLink = ($disableParentLinks && $hasSubmenu && !$isSubmenu);
		
		// Build the link
		if ($isDisabledLink) {
			// For disabled parent links, use a span or # with javascript:void(0)
			$href = 'javascript:void(0)';
			$linkClasses[] = " disabled-link ";
		} else {
			$href = find_url($page['url'], $page['parent']);
		}

		$menu .= '<li class="' . trim($classes) . '"><a href="' . $href . '" class="' . implode(" ", $linkClasses) . '" title="' . encode_quotes(cl($pageTitle)) . '"' . ($isDisabledLink ? ' onclick="return false;"' : '') . '>' . strip_decode($menuText) . '</a>';

		// Add submenu if exists
		$subMenu = build_my_menu($url_nav, $menuTree, $currentpage, $classPrefix, true, $disableParentLinks);
		if (!empty($subMenu)) {
			$menu .= $subMenu;
		}

		$menu .= "</li>\n";
	}
	$menu .= $isSubmenu ? "</ul>\n" : ""; 
	return $menu;
}

function get_my_navigation($currentpage = "", $classPrefix = "", $disableParentLinks = false) { // true/false, Disables parent links
	global $pagesArray, $id;
	if (empty($currentpage)) {
		$currentpage = $id;
	}

	$pagesSorted = subval_sort($pagesArray, 'menuOrder');

	$menuTree = [];
	foreach ($pagesSorted as $page) {
		if ($page['menuStatus'] == 'Y') {
			$parent = !empty($page['parent']) ? $page['parent'] : 0;
			$menuTree[$parent][] = $page;
		}
	}

	if (!empty($menuTree)) {
		$menuHtml = build_my_menu(0, $menuTree, $currentpage, $classPrefix, false, $disableParentLinks);
		echo exec_filter('menuitems', $menuHtml);
	} else {
		echo "<!-- No menu items -->";
	}
}
```
In your theme template, replace the default menu placeholder function call: 

`<?php get_navigation(); ?>`

With your custom call:

`<?php get_my_navigation(); ?>`

or

`<?php get_my_navigation('', 'nav-', false); ?>`

***

**Call 1:** `<?php get_my_navigation(); ?>`

  * No parameters passed - uses all defaults
  * $currentpage = "" → defaults to $id (global variable)
  * $classPrefix = "" → no CSS class prefix
  * $disableParentLinks = false → parent links ARE clickable


**Call 2:** `<?php get_my_navigation('', 'nav-', false); ?>`

  * All parameters explicitly set
  * $currentpage = "" → defaults to $id (global variable)
  * $classPrefix = "nav-" → adds "nav-" prefix to all CSS classes
  * $disableParentLinks = false → parent links ARE clickable

**The Differences in Output:**

Use `get_my_navigation()` when:

  * You don't need custom CSS classes
  * You want simpler, shorter class names
  * You're not worried about CSS conflicts

Use `get_my_navigation('', 'nav-', false)` when:

  * You want to avoid CSS conflicts
  * You want more specific CSS selectors
  * You're working on a large project with many styles
  * You want to easily identify navigation elements in your CSS

Common Usage Patterns:
```php
// Default - simple menu
<?php get_my_navigation(); ?>

// With custom prefix for styling
<?php get_my_navigation('', 'main-nav-', false); ?>

// Disable parent links with prefix
<?php get_my_navigation('', 'main-nav-', true); ?>

// Current page with prefix
<?php get_my_navigation('about', 'main-nav-', false); ?>
```


***


## Get Template

### Description

`get_template($name[, $title])`

Executes a template file and returns its output.

### Parameters

* $name, the name of the template file to execute.
* $title (optional), the title to place on page. This parameter has no effect

### Returns

* the text outputted when the selected template file is executed

## Filename ID

### Description

`filename_id()`

Echoes a css id string with the basename of the current file.

Example: if the current file is ../mytheme/myfile.php, then the string echoed is
id=\“myfile\”

### Parameters

* none

### Returns

* nothing

## Get Filename ID

### Description

`get_filename_id()`

Returns the filename of the current file, minus .php

### Parameters

* none

### Returns

* the basename of the current file; for example if the current file is ../mytheme/myfile.php, then the text returned is “myfile”.

### Description

**many more functions are yet to be documented**
