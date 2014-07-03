This package includes some command-line utilities for working with `docrep` streams, as outlined in [Nothman et al. (2014)](References#docrep-command-line-tools). Further command-line utilities (also described there) require installing [dr-apps-python](https://github.com/schwa-lab/dr-apps-python). Assuming `pip` is available, they can be installed with:

```bash
$ pip install git+https://github.com/schwa-lab/dr-apps-python
```
This will also install the Python docrep API within [Python bindings for libschwa](https://github.com/schwa-lab/libschwa-python). It may therefore be appropriate to only install these in a `virtualenv`.

After installation, running
```bash
$ dr --help
```
should list the available commands. These should include `format`, `split` and others if the Python tools are installed.
