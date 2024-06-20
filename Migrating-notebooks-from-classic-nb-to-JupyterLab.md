
Extension update guide:

| Extension | ClassicNb Extension name | JL/nb7 Extension name | Notes |
| ------------- | ------------- |  ------------- | ------------- | 
| Empinken  | [`nb_extension_empinken`](https://github.com/innovationOUtside/nb_extension_empinken) |[`jupyterlab_empinken_extension`](https://github.com/innovationOUtside/jupyterlab_empinken_extension) | Just update package name |
| Cell execution status  | [`nb_cell_execution_status`](https://github.com/innovationOUtside/nb_cell_execution_status/) | [`jupyterlab_cell_status_extension`](https://github.com/innovationOUtside/jupyterlab_cell_status_extension)| Just update package name |
| Spellchecker | [`nbextensions/spellchecker`](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions/spellchecker/README.html)|[`jupyterlab-contrib/spellchecker`](https://github.com/jupyterlab-contrib/spellchecker)|Just update package name |
|Download zip archive|[`nbzip`](https://github.com/data-8/nbzip)|[`jupyter-archive`](https://github.com/jupyterlab-contrib/jupyter-archive)|Just update package name|
|Skip traceback| [nbextensions/skip-traceback](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions/skip-traceback/readme.html)|[`jupyterlab-skip-traceback`](https://github.com/deshaw/jupyterlab-skip-traceback)| Update package name; [update settings](https://innovationoutside.github.io/ou-tm351-jl-extensions/settings-skip-traceback.html) to show folded trace by default|
|Collapsible headings|[`nbextensions/collapsible_headings`](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions/collapsible_headings/readme.html)|*Native in JL4/nb7*||
|Table of contents|[`nbextensions/toc2`](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions/toc2/README.html)|*Native in JL4/nb7*||


JupyterLab OU branding extension (pending updates to core VCE): [`innovationOUtside/jupyterlab-ou-brand-extension`](https://github.com/innovationOUtside/jupyterlab_ou_brand_extension/)

Tag / metadata update:

|Feature| Classic nb tag / metadata | JL / Nb7 tag / metadata|Notes|
| ------------- | ------------- |  ------------- | ------------- | 
| Collapsible headings|Metadata (collapsed header): `heading_collapsed: true`|Metadata (collapsed header): `"jp-MarkdownHeadingCollapsed": true` | Optional 'hidden' metadata in collapsed hidden cells can be removed.|

A command line tool to update notebook cell tag/metadata will be available here by Weds 26/6/24 at the latest.