Find config dir:

    python3 -m jupyter --config-dir

Create notebook config:

    python3 -m notebook --generate-config

or (does the same thing)

    python3 -m jupyterlab --generate-config

Original `FileContentsManager`:
https://github.com/jupyter/notebook/blob/master/notebook/services/contents/filemanager.py

https://github.com/prabhuramachandran/ipyaml/blob/master/ipyaml/contents_manager.py:

    c.NotebookApp.contents_manager_class = 'ipyaml.api.YAMLContentsManager'

https://github.com/mwouts/jupytext/blob/master/jupytext/contentsmanager.py:

    c.NotebookApp.contents_manager_class = "jupytext.TextFileContentsManager"

https://github.com/aaren/notedown/blob/master/notedown/contentsmanager.py

    c.NotebookApp.contents_manager_class = 'notedown.NotedownContentsManager'

https://github.com/grst/ipymd/blob/grst/ipymd/core/contents_manager.py

    c.NotebookApp.contents_manager_class = 'ipymd.IPymdContentsManager'
    c.IPymdContentsManager.format = 'rmarkdown'

https://github.com/jupyterlab/jupyterlab/issues/4924:

```python
from notebook.services.contents.filemanager import FileContentsManager


class SampleFileContentsManager(FileContentsManager):
    def get(self, path, content=True, type=None, format=None):
        """ Takes a path for an entity and returns its model"""
        path = path.strip('/')

        if self.exists(path) and \
                (type == 'notebook' or
                 (type is None and (
                         path.endswith('.ipynb') or path.endswith(
                     '.ipynb2')))):
            return self._notebook_model(path, content=content)
        else:
            return super(SampleFileContentsManager, self) \
                .get(path, content, type, format)


c.NotebookApp.contents_manager_class = SampleFileContentsManager
```