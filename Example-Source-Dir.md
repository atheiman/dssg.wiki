An example blog source directory with two categories would look like so:

```
example-blog/templates/
                       pages/
                             index.html
                       includes/
                                base.html
             categories/
                        technology/
                                   category-config.json
                                   index.html
                                   posts/
                                         google-nexus-6-and-9.md
                                         nvidia-shield.md
                        webdev/
                               category-config.json
                               index.html
                               posts/
                                     django-intro.md
                                     bootstrap-intro.md
```

In this example, each category has one `index.html` category page. Remember that category pages are optional.
It is also possible to create a category directory with out a `posts/` directory if you only wanted to create category pages in a category.
