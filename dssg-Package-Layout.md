The `dssg` script is dropped in the appropriate `bin/` directory, [as described in the Python `distutil` docs](https://docs.python.org/2/distutils/setupscript.html#installing-scripts).
```
dssg/
     __init.py__
     generate.py     # script that wraps and steps through the dssg generation process
     checks.py       # checks and setup tasks to be performed before dssg generation process
     defaults.py     # default configuration values
     settings.py     # settings for dssg django project
     parsers.py      # tools for parsing category directories and post markdown source files
     writers.py      # tools for writing pages, category pages, and posts to the output directory
     static_site/    # dssg django app
                 __init__.py
                 models.py    # Category and Post model definitions
                 urls.py      # urls for linking to pages, category pages, and posts
                 views.py     # page and post views
bin/dssg    # command line tool to generate static site (simply calls dssg/generate.py)
example-source-dir/    # example source directory that a static site could be generated from
```