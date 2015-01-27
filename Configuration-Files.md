# Configuration Files

`dssg my-source-dir --config=config.py` will generate a static site from `my-source-dir/` with various configuration options set in `config.py`. To override a setting, just assign the variable in your config file. The config file must follow proper python syntax. Below is each possible config variable to be set in a config file, its default, and a brief explanation.  
Overriding a configuration is not complex. For example, if you wanted to override `CATEGORIES_DIR` to `cats` so that you could place your categories in `cats/`, create a file named `config.py` with the following contents:

```python
CATEGORIES_DIR = 'cats'
```

And generate your static site with the command:

```shell
dssg my-source-dir --config=config.py
```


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
