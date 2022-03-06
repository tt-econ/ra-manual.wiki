We follow Python's style guide [PEP 8](https://www.python.org/dev/peps/pep-0008/#programming-recommendations).

For Python packages, we use automatic documentation with [Sphinx](https://www.sphinx-doc.org/en/master/) through the Python docstrings, and automating the updating process with [GitHub Actions](https://docs.github.com/en/actions). See [ttmake package](http://github.com/ttecon/ttmake) for an example.

Supplemental resources:

* [The Hitchhiker’s Guide to Python](http://docs.python-guide.org/en/latest/), especially the sections on [coding style](http://docs.python-guide.org/en/latest/writing/style/) and [packaging conventions](http://docs.python-guide.org/en/latest/writing/structure/).

* [Google's Python Style Guide](https://google.github.io/styleguide/pyguide.html), especially recommendations concerning [string formatting](https://google.github.io/styleguide/pyguide.html#Strings) and the rule to always explicitly close [files and sockets](https://google.github.io/styleguide/pyguide.html?showone=Files_and_Sockets#Files_and_Sockets). 

Additional notes:

- When opening text files for writing or appending text, use open's option `mode = "wb"` or `mode = "ab"` respectively to write in binary mode. This improves portability across operating systems.

- When opening text files for reading, use open's option `mode = "rU"` to enable universal newline support.