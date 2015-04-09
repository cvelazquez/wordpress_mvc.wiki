# Welcome to the MVC Base Plugin for Wordpress wiki!

First of all, it's not a wordpress plugin, it's a mini MVC framework to build wordpress plugins and it's based on CakePHP (convention over configuration). Some of it's features are:

* MVC architecture in your plugins (maintainability)
* A pretty good and easy plugin skeleton
* Real namespacing for your plugins
* Avoid to create function names as aVeryCoolPlugin_activate and stop worrying of create unique function names
* Automatic slugs for your menu items (using the defaultMenus attribute)
* Automatic submenu items (using the defaultMenus attribute)
* Automatic AJAX handler mapping to your controllers methods
* An easier way to add css, images and scripts
* A better way to return content by using Views instead of functions echoing
* A simplified way to create shortcodes
* Just drop it in your wordpress and start extending your plugins

As many MVC frameworks, every request is mapped to a method in a `Controller` class. With this MVC you can create your own `Controllers` and `Views` to serve every request to your plugin and also appliyin to plugin shortcodes.

It's based on CakePHP (some rules, folder structure and naming conventions) to give CakePHP's developers a friendly and organized way to create their plugins. Even if you don't know CakePHP it will result friendly.