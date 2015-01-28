Your project source directory should contain a configuration file, `config.py` at the top level alongside `categories/` and `templates/`. Configuration files are used to override any configuration option. Just assign the variable to your desired value in `config.py`. The config file must follow proper python syntax. Below is each possible config variable to be set in a config file, its default, and a brief explanation.

In the future, support may be added to assign other variables in a configuration file which would become available in all templates.

> **Note**  
> In the future, support may be added to name your configuration file something other than `config.py`. But for now, just name it `config.py`.


#### `URL_PREFIX`
Default: `''`  
String to prepend to all generated urls. No trailing slash.


#### `GLOBAL_CONTEXT`
Default: `{}`  
Dictionary object used to store additional template context variables. For example, if you wanted to include your site name on a template, you could set this to `{'site_name': 'My Site'}`. Then access the variable in any template with `{{ GLOBAL_CONTEXT.site_name }}`.


#### `DEFAULT_POST_FILE_EXTENSION`
Default: `'.html'`  
When multiple post templates exist in a directory, this file extension is used for the `Post` objects' `url` property. So if a post is rendered with `post.html` and `post.json`, the `url` property will be set to `some-category/some-post.html`.


#### `OUTPUT_DIR`
Default: `'output'`  
Relative path to the output directory. The directory should not exists.


#### `OUTPUT_BACKUP_DIR`
Default: `'output-backup'`  
Relative path to output backup directory. If `OUTPUT_DIR` exists and is not empty it is moved to `OUTPUT_BACKUP_DIR` each time a static site is generated.


#### `CATEGORIES_DIR`
Default: `'categories'`  
Name of directory containing categories.


#### `CATEGORY_CONFIG_FILE`
Default: `'category-config.json'`  
Name of category configuration JSON file.


#### `POST_TEMPLATES_MATCH`
Default: `'post.*'`  
String to match post templates against. Every post in a category's `posts/` directory is rendered with every template in the category that matches this string (this is performed by [fnmatch](https://docs.python.org/2/library/fnmatch.html)). This allows posts to potentially be rendered as html and JSON, so a post would be available at `my-category/my-post.html` and `my-category/my-post.json`.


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


#### `STATIC_DIR`
Default: `'static'`  
Name of directory containing static files. This directory is copied into the root of the output directory.


#### `AUTHOR_DEFAULT`
Default: `'Anonymous'`  
String to be used as post objects' `author` attribute if not specified in a post markdown source file's metadata.


#### `PUBLISHED_DEFAULT`
Default: `True`  
Boolean value to be used as post objects' `published` attribute if not specified in a post markdown source file's metadata.


#### `DATE_INPUT_FORMATS`
Default:
```
(
    '%Y-%m-%d', '%m/%d/%Y', '%m/%d/%y', # '2006-10-25', '10/25/2006', '10/25/06'
    '%b %d %Y', '%b %d, %Y',            # 'Oct 25 2006', 'Oct 25, 2006'
    '%d %b %Y', '%d %b, %Y',            # '25 Oct 2006', '25 Oct, 2006'
    '%B %d %Y', '%B %d, %Y',            # 'October 25 2006', 'October 25, 2006'
    '%d %B %Y', '%d %B, %Y',            # '25 October 2006', '25 October, 2006'
)
```
Iterable of [`DATE_INPUT_FORMATS`](https://docs.djangoproject.com/en/1.7/ref/settings/#date-input-formats). Used to parse the post markdown source metadata `date` attribute.


#### `DATE_FORMAT`
Default: `'N j, Y'` (e.g. Feb. 4, 2003)  
[Equivalent to Django's `DATE_FORMAT`](https://docs.djangoproject.com/en/1.7/ref/settings/#date-format). Used for rendering the `Post.date` attribute in templates.


#### `SHORT_DATE_FORMAT`
Default: `'m/d/Y'` (e.g. 12/31/2003)  
[Equivalent to Django's `SHORT_DATE_FORMAT`](https://docs.djangoproject.com/en/1.7/ref/settings/#short-date-format). Provides a second formatting that can be used for rendering the `Post.date` attribute in templates.


#### `TEMP_DB`
Default: `'db.sqlite3'`  
Name of temporary sqlite database used to store `Category` and `Post` instances. This db is created and destroyed during static site generation, so there is not much reason to change it.
