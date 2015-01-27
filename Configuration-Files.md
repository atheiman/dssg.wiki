Your project source directory should contain a configuration file, `config.py` at the top level alongside `categories/` and `templates/`. Configuration files are used to override any configuration option. Just assign the variable to your desired value in `config.py`. The config file must follow proper python syntax. Below is each possible config variable to be set in a config file, its default, and a brief explanation.

> **Note**  
> In the future it may be possible to name your configuration file something other than `config.py` and specify it with the command `dssg my-source-dir --config-file=custom-config.py`. But for now, just name it `config.py`.

> **Note**
> In the future it may be possible to assign other variables here which would become available in all templates.


#### `URL_PREFIX`
Default: ''  
String to prepend to all generated urls. No trailing slash.


#### `OUTPUT_DIR`
Default: `'output'`  
Relative path to the output directory. The directory should not exists.


#### `CATEGORIES_DIR`
Default: `'categories'`  
Name of directory containing categories.


#### `CATEGORY_CONFIG_FILE`
Default: `'category-config.json'`  
Name of category configuration JSON file.


#### `POST_TEMPLATE_NAME`
Default: `'post.html'`  
Name of template located at `categories/my-category/post.html` to be used for rendering posts in the category.


#### `POSTS_DIR`
Default: `'posts'`  
Name of directory containing posts.


#### `TEMPLATES_DIR`
Default: `'templates'`  
Name of directory containing INCLUDES_DIR and PAGES_DIR.


#### `INCLUDES_DIR`
Default: `'includes'`  
Name of directory containing templates to be included or extended by pages or posts.


#### `PAGES_DIR`
Default: `'pages'`  
Name of directory containing templates to be rendered as pages in the root of the output directory.


#### `AUTHOR_DEFAULT`
Default: `''`  
String to be used as post objects' `author` attribute if not specified in a post markdown source file's metadata.


#### `DATE_FORMAT`
Default: `'%b %d %Y'`  
String used to convert post markdown source metadata `date` values into python date objects. This default handles date strings similar to `Jun 26 2015`. To override, review [Python's `datetime` `strftime()` and `strptime()` guide](https://docs.python.org/2/library/datetime.html#strftime-and-strptime-behavior).
