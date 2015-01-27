An example site source directory with two categories would look like so:

```
example-site/
             private.txt
             config.py
             templates/
                       pages/
                             index.html
                       includes/
                                base.html
             categories/
                        technology/
                                   category-config.json
                                   index.html
                                   post.html
                                   post.json
                                   posts/
                                         google-nexus-6-and-9.md
                                         nvidia-shield.md
                        webdev/
                               category-config.json
                               index.html
                               post.html
                               posts/
                                     django-intro.md
                                     bootstrap-intro.md
             static/
                    style.css
                    script.js
```

Some notes:

- In this example, each category has one `index.html` category page. Remember that category pages are optional.

- Any file not contained inside `templates/` or `categories/` is not parsed. So `private.txt` and `config.py` will not be copied to the output directory.

- `config.py` is used to set configuration options for the static site. It will not be copied to the output directory.

- `base.html` could be extended by any template in the entire project.

- `category-config.json` files are used to set category specific configurations.

- `post.html` and `post.json` are used for rendering posts in the technology category. The Nvidia Shield post would be available at `technology/nvidia-shield.html` and `technology/nvidia-shield.json`.

- It is also possible to create a category directory without a `posts/` directory if you only wanted to create category pages in a category. In this case, there would be no reason to include a `post.html` for rendering posts.

- `static/` is copied as is to the output directory. Static css and javascript should be placed here.
