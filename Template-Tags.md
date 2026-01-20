Our themes have an extensive function list that developers and site owners can use to customize their GetSimple CMS themes. All these functions can be used anywhere in any theme file.

## Echo / output functions

***

**get_page_content()**

```php
<?php get_page_content(); ?>
```

Echos the page's content. No options.

***

**getPageContent(), returnPageContent()**

```php
<?php getPageContent('slug'); ?>
<?php returnPageContent('slug'); ?>
```

Echos or returns slug's content (slug's URI/name as option). Use this function if you want to display certain slug's content on all pages. This function comes in handy for those, who want to have custom content boxes in template, and display them on f.e. homepage.

***

**get_page_excerpt( $n=200, $html=false )**

```php
<?php get_page_excerpt($length, $html); ?>
```

Echos an excerpt of the page's content. You can also set the length of the excerpt in characters and if HTML should be included in the excerpt. $length default is 200, $html default is FALSE. Since version 2.02

***

**get_page_meta_keywords( $echo=true )**

```php
<?php get_page_meta_keywords(); ?>
```

Echos/Returns the page's keywords and/or tags. No options.

***

**get_page_meta_desc( $echo=true )**

```php
<?php get_page_meta_desc(); ?>
```

Echos/Returns the page's META description. No options.

***

**get_page_title( $echo=true )**

```php
<?php get_page_title(); ?>
```

Echos/Returns the page's title. No options.

***

**get_page_clean_title( $echo=true)**

```php
<?php get_page_clean_title(); ?>
```

Echos/Returns the page's title, stripped of all HTML. No options.

***

**get_page_slug( $echo=true)**

```php
<?php get_page_slug(); ?>
```

Echos/Returns the page's slug. No options. Example would be the word 'download' in the URL get-simple.info/download.

***

**get_page_url( $echo=false )**

```php
<?php get_page_url(); ?>
```

Echos/Returns the page's full URL. Options: TRUE for “return”, FALSE or blank for “echo”. Example would be get-simple.info/

***

**get_parent( $echo=true )**

```php
<?php get_parent(); ?>
```

This will echo/return the slug value of a particular page's parent

***

**get_page_date( $i="l, F jS, Y - g:i A",$echo=true )**

```php
<?php get_page_date(); ?>, <?php get_page_date('F jS, Y'); ?>
```

Echos the page's last saved date. Option is not needed, but can be used for formatting: use any string combination [from PHP's date function](http://www.php.net/date). 
Default format is “l, F jS, Y - g:i A”

***

**get_header( $full=true )**

```php
<?php get_header(); ?>
```

Echos the page's header. No options. This automatically creates the 2 meta tags ('description', 'keywords', 'canonical' and 'generated'). If $full is FALSE, will not generate the <link rel=“canonical” …>. Place this code within your theme's <head> </head> tags. Many plugins need this tag to be in place.

***

**get_footer()**

```php
<?php get_footer(); ?>
```

Echos the page's footer. No options. This mainly is used to introduce a plugin hook that can be called at the bottom of any template footer. Many plugins need this tag to be in place.

***

**get_site_url( $echo=true )**

```php
<?php get_site_url(); ?>
```

Echos/Returns the website's domain. No options. For example, this echos get-simple.info from any page on the GetSimple website.

***

**get_theme_url( $echo=true )**

```php
<?php get_theme_url(); ?>
```
Echos/Returns the website's theme directory URL. No options.

***

**get_data_uploads( $echo=true )**

```php
<?php get_data_uploads(); ?>
```
Echos/Returns the website's Data/Uploads directory URL. No options.

***

**get_site_name( $echo=true )**

```php
<?php get_site_name(); ?>
```

Echos/Returns the website's title. Options: TRUE for “return”, leave blank for “echo”. Site name is taken from the settings page.

***

**get_site_credits( $text ='Powered by ' )**

```php
<?php get_site_credits(); ?>
```

Echos the string “Powered by GetSimple Version”. Option: Specify the text to prefix.

***

**get_component($id)**

```php
<?php get_component( 'component_slug' ); ?>
```

Echos the component's contents. Required option is the component slug, which can be taken from the components page within the theme page.

***

**get_navigation( $currentpage = get_page_slug(false), $classPrefix = "" )**

```php
<?php get_navigation(); ?>
```

or multiple calls on a page with distinct class added:

```php
<?php get_navigation($currentpage, 'main-nav '); ?>

<?php get_navigation($currentpage, 'mobile-nav '); ?>
```

Returns a list of pages that are added to the main menu from each of their edit screens. Required option is what is shown above. This creates a class of 'current' on the <\li> element that is currently the active page. You need to supply the `<ul>` or `<ol>`.

get_navigation will add a class to each menu `<li>` with the id of the menu items slug, if these slug classes conflict with other css rules (BUG #605), say generic ones such as .menu .main then you can add an optional prefix that will be prepended to the class names to make them more unique and less likely to conflict with other classes.

***

**menu_data( $id = null, $xml=false )**

```php
<?php menu_data(); ?>, <?php menu_data('page-slug'); ?>
```

This function outputs an array of menu specific data for developers to create their own menus instead of using the GS default get_navigation() function. If you pass it a slug of a specific page, you will only get that page's menu data.

***

## Return Functions

**return_page_title()**

```php
<?php return_page_title(); ?>
```

Returns the page's title. No options, since 2.0

***

**return_page_slug()**

```php
<?php return_page_slug(); ?>
```

Same as get_page_slug, but it returns the slug. No options. Can be used to make page-specific IDs for CSS styling.

***

**return_site_ver()**

```php
<?php return_site_ver(); ?>
```

Returns the version of GetSimple you are running. No options.

---

# New Theme Functions (v3.4)

These functions extend the theme API of GetSimple CMS CE with better navigation, SEO, social integration, CSS helpers, and page-tree utilities.

---

## Navigation & Hierarchy

### `get_breadcrumbs($title_type = 'title', $separator = ' &raquo; ', $home_text = 'Home', $echo = true)`

Generates breadcrumb navigation based on the current page hierarchy.

**Behavior:**
- Starts with a link to the homepage using `$home_text`.
- `$title_type` displays either Page Title (`title`) or Menu Text (`menu`) for link display.
- Walks up through parent pages and builds a trail.
- Appends the current page as a non-linked element at the end.

**Example:**
```php
<?php get_breadcrumbs('title', ' > ', 'Home'); ?>
```
or
```php
<?php get_breadcrumbs('menu', ' > ', 'Home'); ?>
```

**Output:**
```html
<nav class="breadcrumbs" aria-label="breadcrumb">
    <a href="http://yoursite.com/">Home</a> > 
    <a href="http://yoursite.com/services/">Services</a> > 
    <span class="current">Web Design</span>
</nav>
```

---

### `get_sibling_pages($echo = true)`

Outputs a list of sibling pages (pages that share the same parent as the current page).

**Behavior:**
- Collects all pages whose `parent` matches the current page's parent.
- Filters only menu-visible (`menuStatus == 'Y'`) and non-private pages.
- Returns `<ul class="sibling-nav">` with links; current page gets class `current`.

**Example:**
```php
<?php get_sibling_pages(); ?>
```

**Output:**
```html
<ul class="sibling-nav">
    <li><a href="http://yoursite.com/services/web-design/">Web Design</a></li>
    <li class="current"><a href="http://yoursite.com/services/seo/">SEO</a></li>
    <li><a href="http://yoursite.com/services/marketing/">Marketing</a></li>
</ul>
```

---

### `get_adjacent_pages($echo = true)`

Creates Previous / Next navigation within the current page's siblings.

**Behavior:**
- Builds an ordered sibling list based on `menuOrder`.
- Finds the index of the current page.
- If a previous sibling exists, prints a link with class `prev-page`.
- If a next sibling exists, prints a link with class `next-page`.

**Example:**
```php
<?php get_adjacent_pages(); ?>
```

**Output:**
```html
<nav class="adjacent-nav">
    <a href="http://yoursite.com/services/web-design/" class="prev-page">&laquo; Web Design</a>
    <a href="http://yoursite.com/services/marketing/" class="next-page">Marketing &raquo;</a>
</nav>
```

---

### `get_child_pages($parent_slug = null, $echo = true)`

Lists all child pages of a given parent, or of the current page if no parent is specified.

**Behavior:**
- If `$parent_slug` is `null`, uses the current page slug.
- Collects pages whose `parent` matches `$parent_slug`.
- Filters only menu-visible and non-private pages.
- Outputs `<ul class="child-pages">` with links, ordered by `menuOrder`.

**Examples:**
```php
<?php get_child_pages(); ?>           <!-- children of current page -->
<?php get_child_pages('services'); ?> <!-- children of page 'services' -->
```

**Output:**
```html
<ul class="child-pages">
    <li><a href="http://yoursite.com/services/web-design/">Web Design</a></li>
    <li><a href="http://yoursite.com/services/seo/">SEO</a></li>
    <li><a href="http://yoursite.com/services/marketing/">Marketing</a></li>
</ul>
```

---

### `has_children($parent_slug = null)`

Checks if a page has visible, non-private child pages.

**Behavior:**
- Defaults to the current page if `$parent_slug` is `null`.
- Returns `true` if at least one child page exists that:
  - has `parent == $parent_slug`
  - `menuStatus == 'Y'`
  - `private != 'Y'`.

**Example:**
```php
<?php if (has_children()) : ?>
    <div class="section-children">
        <h3>Subpages:</h3>
        <?php get_child_pages(); ?>
    </div>
<?php endif; ?>
```

---

### `get_sitemap($parent = '', $depth = 0, $max_depth = 3)`

Generates a hierarchical sitemap as nested lists.

**Parameters:**
- `$parent` - Starting parent slug (empty string = top level)
- `$depth` - Current recursion depth (start with 0)
- `$max_depth` - Maximum nesting level to display

**Behavior:**
- Recursively walks the page tree starting from `$parent`.
- Stops when the current `$depth` exceeds `$max_depth`.
- Returns `<ul class="sitemap-level-{depth}">` with links and nested `<ul>` for children.

**Example:**
```php
<?php echo get_sitemap('', 0, 3); ?>
```

**Output:**
```html
<ul class="sitemap-level-0">
    <li><a href="http://yoursite.com/about/">About</a></li>
    <li><a href="http://yoursite.com/services/">Services</a>
        <ul class="sitemap-level-1">
            <li><a href="http://yoursite.com/services/web-design/">Web Design</a></li>
            <li><a href="http://yoursite.com/services/seo/">SEO</a></li>
        </ul>
    </li>
    <li><a href="http://yoursite.com/contact/">Contact</a></li>
</ul>
```

---

## Page Checking & Context

### `get_custom_field($field_name, $default = '', $echo = true)`

Intended helper to get a custom or extra field value for the current page.

**Note:** This function assumes custom fields are stored in a global variable or plugin. The default implementation may need adjustment based on your custom fields setup.

**Typical usage:**
- Displaying additional meta data like subtitles, labels, or custom options defined per page.

**Conceptual example:**
```php
<?php
// Example: display a page subtitle, if defined
get_custom_field('subtitle', '');
?>
```

---

### `is_page($slug)`

Checks if the current page matches the given slug.

**Parameters:**
- `$slug` - Page slug to check against

**Returns:** `true` if current page matches, `false` otherwise

**Example:**
```php
<?php if (is_page('about')) : ?>
    <h1>About us</h1>
    <p>Welcome to our about page!</p>
<?php endif; ?>
```

---

### `is_parent($parent_slug)`

Checks if the current page has the given parent.

**Parameters:**
- `$parent_slug` - Parent slug to check against

**Returns:** `true` if current page has this parent, `false` otherwise

**Example:**
```php
<?php if (is_parent('services')) : ?>
    <div class="services-child-header">
        <p>You are viewing one of our services</p>
    </div>
<?php endif; ?>
```

---

### `is_homepage()`

Checks if the current page is the homepage.

**Returns:** `true` if current page is homepage, `false` otherwise

**Example:**
```php
<body <?php body_class(); ?>>
    <?php if (is_homepage()) : ?>
        <div class="hero">
            <h1>Welcome to our website!</h1>
        </div>
    <?php else : ?>
        <div class="page-header">
            <h1><?php get_page_title(); ?></h1>
        </div>
    <?php endif; ?>
</body>
```

---

## Theme Assets & Layout

### `theme_asset($path, $echo = true)`

Returns the full URL to any asset within the current theme (CSS, JS, images, etc.).

**Parameters:**
- `$path` - Relative path to asset from theme root
- `$echo` - If true, echoes the URL; if false, returns it

**Behavior:**
- Builds a URL like: `SITEURL/theme/TEMPLATE/{path}`.

**Examples:**
```php
<link rel="stylesheet" href="<?php theme_asset('css/style.css'); ?>">
<link rel="stylesheet" href="<?php theme_asset('css/responsive.css'); ?>">
<script src="<?php theme_asset('js/main.js'); ?>"></script>

<?php 
// Store URL in variable
$logo_url = theme_asset('images/logo.png', false);
?>
```

---

### `theme_image($filename, $alt = '', $class = '', $echo = true)`

Outputs a complete `<img>` tag for an image inside the theme's `images/` folder.

**Parameters:**
- `$filename` - Image filename (relative to theme/images/)
- `$alt` - Alt text for accessibility
- `$class` - CSS classes
- `$echo` - If true, echoes the tag; if false, returns it

**Behavior:**
- Builds `src` from `SITEURL`, current theme, and `images/` folder.
- Optionally adds `alt` and `class` attributes.

**Example:**
```php
<?php theme_image('logo.png', 'Site Logo', 'logo'); ?>
<?php theme_image('banner.jpg', 'Homepage Banner', 'hero-image'); ?>
```

**Output:**
```html
<img src="http://yoursite.com/theme/mytheme/images/logo.png" alt="Site Logo" class="logo" />
```

---

### `body_class($additional_classes = [])`

Generates the `class="..."` attribute for the `<body>` tag based on page context.

**Parameters:**
- `$additional_classes` - Array of custom classes to add

**Automatically added classes:**
- `page-{slug}` – e.g. `page-about`
- `template-{TEMPLATE}` – current theme name
- Either `child-page` + `parent-{parent}` or `top-level`
- `home` – if current page is homepage
- `has-children` – if the page has child pages
- `logged-in` – if an admin user is logged in

**Example:**
```php
<body <?php body_class(['custom-layout', 'no-js']); ?>>
    <!-- page content -->
</body>
```

**Output:**
```html
<body class="page-about template-mytheme top-level custom-layout no-js">
```

---

## SEO & Social Media

### `get_og_tags()`

Generates Open Graph meta tags for richer link previews on social networks (Facebook, LinkedIn, etc.).

**Behavior:**
- Sets `og:type` to `website`.
- Sets `og:title` from the page title.
- If meta description exists, uses it as `og:description`.
- Sets `og:url` to the full page URL.
- If the content contains an `<img>` tag, uses the first image as `og:image`.

**Example:**
```php
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title><?php get_page_clean_title(); ?></title>
  <?php get_header(); ?>
  <?php get_og_tags(); ?>
</head>
```

**Output:**
```html
<meta property="og:type" content="website" />
<meta property="og:title" content="About Us - Company Name" />
<meta property="og:description" content="Learn more about our company and team" />
<meta property="og:url" content="http://yoursite.com/about/" />
<meta property="og:image" content="http://yoursite.com/data/uploads/team.jpg" />
```

---

### `get_twitter_card()`

Generates Twitter Card meta tags (summary card).

**Behavior:**
- `twitter:card = summary`
- `twitter:title` from page title
- `twitter:description` from meta description, if available.

**Example:**
```php
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title><?php get_page_clean_title(); ?></title>
  <?php get_header(); ?>
  <?php get_og_tags(); ?>
  <?php get_twitter_card(); ?>
</head>
```

**Output:**
```html
<meta name="twitter:card" content="summary" />
<meta name="twitter:title" content="About Us - Company Name" />
<meta name="twitter:description" content="Learn more about our company and team" />
```

---

## CSS Helpers

### `is_active($page_slug, $active_class = 'active', $echo = true)`

Helper for adding an "active" CSS class to menu items when they match the current page.

**Parameters:**
- `$page_slug` - Page slug to check
- `$active_class` - Class name to return when active (default: 'active')
- `$echo` - If true, echoes the class; if false, returns it

**Behavior:**
- If current page slug equals `$page_slug`, returns `$active_class`, otherwise an empty string.

**Example:**
```php
<nav>
    <ul>
        <li class="<?php is_active('home'); ?>">
            <a href="<?php get_site_url(); ?>">Home</a>
        </li>
        <li class="<?php is_active('about'); ?>">
            <a href="<?php echo find_url('about', ''); ?>">About</a>
        </li>
        <li class="<?php is_active('services'); ?>">
            <a href="<?php echo find_url('services', ''); ?>">Services</a>
        </li>
        <li class="<?php is_active('contact'); ?>">
            <a href="<?php echo find_url('contact', ''); ?>">Contact</a>
        </li>
    </ul>
</nav>
```

**Custom active class:**
```php
<li class="nav-item <?php is_active('about', 'current'); ?>">
    <a href="<?php echo find_url('about', ''); ?>">About</a>
</li>
```

---

### `is_parent_active($parent_slug, $active_class = 'active', $echo = true)`

Helper for adding an "active" CSS class to parent menu items when the current page is within that section.

**Parameters:**
- `$parent_slug` - Parent slug to check
- `$active_class` - Class name to return when active (default: 'active')
- `$echo` - If true, echoes the class; if false, returns it

**Behavior:**
- If the current page's parent equals `$parent_slug`, returns `$active_class`.

**Example:**
```php
<nav>
    <ul>
        <li class="<?php is_parent_active('services'); ?>">
            <a href="<?php echo find_url('services', ''); ?>">Services</a>
            <?php if (is_parent('services')) : ?>
                <ul class="submenu">
                    <?php get_sibling_pages(); ?>
                </ul>
            <?php endif; ?>
        </li>
    </ul>
</nav>
```

**Use case:** Highlighting the main "Services" menu item when viewing any service subpage (Web Design, SEO, Marketing, etc.).

---

## Complete Theme Example

Here's a complete example of a theme template using the new functions:

```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?php get_page_clean_title(); ?> - <?php get_site_name(); ?></title>

    <?php get_header(); ?>
    <?php get_og_tags(); ?>
    <?php get_twitter_card(); ?>

    <link rel="stylesheet" href="<?php theme_asset('css/style.css'); ?>">
</head>
<body <?php body_class(['custom-theme']); ?>>

    <header>
        <div class="logo">
            <?php theme_image('logo.png', get_site_name(false), 'site-logo'); ?>
        </div>

        <nav class="main-nav">
            <ul>
                <li class="<?php is_active('index'); ?>">
                    <a href="<?php get_site_url(); ?>">Home</a>
                </li>
                <li class="<?php is_active('about'); ?>">
                    <a href="<?php echo find_url('about', ''); ?>">About</a>
                </li>
                <li class="<?php is_parent_active('services'); ?>">
                    <a href="<?php echo find_url('services', ''); ?>">Services</a>
                </li>
                <li class="<?php is_active('contact'); ?>">
                    <a href="<?php echo find_url('contact', ''); ?>">Contact</a>
                </li>
            </ul>
        </nav>
    </header>

    <?php if (!is_homepage()) : ?>
        <?php get_breadcrumbs(' » ', 'Home'); ?>
    <?php endif; ?>

    <main>
        <article>
            <h1><?php get_page_title(); ?></h1>
            <?php get_page_content(); ?>
        </article>

        <?php if (has_children()) : ?>
            <aside class="child-pages-sidebar">
                <h3>In this section:</h3>
                <?php get_child_pages(); ?>
            </aside>
        <?php endif; ?>

        <?php if (!is_homepage() && !empty(get_parent(false))) : ?>
            <nav class="page-navigation">
                <?php get_adjacent_pages(); ?>
            </nav>
        <?php endif; ?>
    </main>

    <footer>
        <div class="sitemap">
            <h4>Sitemap</h4>
            <?php echo get_sitemap('', 0, 2); ?>
        </div>

        <p><?php get_site_credits(); ?></p>
    </footer>

    <script src="<?php theme_asset('js/main.js'); ?>"></script>
    <?php get_footer(); ?>
</body>
</html>
```

---

## Styling Tips

### Breadcrumbs
```css
.breadcrumbs {
    padding: 10px 0;
    font-size: 0.9em;
}

.breadcrumbs a {
    color: #0066cc;
    text-decoration: none;
}

.breadcrumbs a:hover {
    text-decoration: underline;
}

.breadcrumbs .current {
    color: #666;
}
```

### Adjacent Navigation
```css
.adjacent-nav {
    display: flex;
    justify-content: space-between;
    margin: 30px 0;
    padding: 20px 0;
    border-top: 1px solid #ddd;
    border-bottom: 1px solid #ddd;
}

.adjacent-nav .prev-page {
    margin-right: auto;
}

.adjacent-nav .next-page {
    margin-left: auto;
}
```

### Sitemap
```css
.sitemap ul {
    list-style: none;
    padding-left: 0;
}

.sitemap .sitemap-level-1 {
    padding-left: 20px;
}

.sitemap .sitemap-level-2 {
    padding-left: 40px;
}

.sitemap a {
    display: block;
    padding: 5px 0;
    color: #333;
    text-decoration: none;
}

.sitemap a:hover {
    color: #0066cc;
}
```
