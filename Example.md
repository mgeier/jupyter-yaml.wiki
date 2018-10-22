A manually written example, based on `code-cells.ipynb` from the `nbsphinx` docs.

```yml
---
cells:
- cell_type: markdown
  source: |+2
    This notebook is part of the `nbsphinx` documentation:
    http://nbsphinx.readthedocs.io/.
  metadata: {
    "nbsphinx": "hidden"
  }
- cell_type: markdown
  source: |+2
    # Code Cells
    
    ## Code, Output, Streams
    
    An empty code cell:
  metadata: {}
- cell_type: code
  source: |+2
    
  outputs:
  execution_count: null
  metadata: {}
- cell_type: "code"
  source: |+2


    # 2 empty lines before, 1 after

  outputs:
  execution_count: null
  metadata: {}
- cell_type: code
  source: |+2
    display({
        'text/x-python': 'print("Hello, world!")',
        'text/x-haskell': 'main = putStrLn "Hello, world!"',
    }, raw=True)
  outputs:
  - output_type: display_data
    data:
      text/x-haskell: |+2
        main = putStrLn "Hello, world!"
      text/x-python: |+2
        print("Hello, world!")
    metadata: {}
  execution_count: 22
  metadata: {}
- cell_type: code
  source: |+2
    print('BEWARE: \x1b[1;33;41mugly colors\x1b[m!', file=sys.stderr)
  outputs:
  - output_type: stream
    name: stderr
    text: |+2
      BEWARE: \u001b[1;33;41mugly colors\u001b[m!
  execution_count: 23
  metadata: {
    "scrolled": true
  }
metadata: {
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.6.7rc1"
  }
}
nbformat: 4
nbformat_minor: 2
...
```

[js-yaml link](http://nodeca.github.io/js-yaml/#yaml=LS0tCmNlbGxzOgotIGNlbGxfdHlwZTogbWFya2Rvd24KICBzb3VyY2U6IHwrMgogICAgVGhpcyBub3RlYm9vayBpcyBwYXJ0IG9mIHRoZSBgbmJzcGhpbnhgIGRvY3VtZW50YXRpb246CiAgICBodHRwOi8vbmJzcGhpbngucmVhZHRoZWRvY3MuaW8vLgogIG1ldGFkYXRhOiB7CiAgICAibmJzcGhpbngiOiAiaGlkZGVuIgogIH0KLSBjZWxsX3R5cGU6IG1hcmtkb3duCiAgc291cmNlOiB8KzIKICAgICMgQ29kZSBDZWxscwogICAgCiAgICAjIyBDb2RlLCBPdXRwdXQsIFN0cmVhbXMKICAgIAogICAgQW4gZW1wdHkgY29kZSBjZWxsOgogIG1ldGFkYXRhOiB7fQotIGNlbGxfdHlwZTogY29kZQogIHNvdXJjZTogfCsyCiAgICAKICBvdXRwdXRzOgogIGV4ZWN1dGlvbl9jb3VudDogbnVsbAogIG1ldGFkYXRhOiB7fQotIGNlbGxfdHlwZTogImNvZGUiCiAgc291cmNlOiB8KzIKCgogICAgIyAyIGVtcHR5IGxpbmVzIGJlZm9yZSwgMSBhZnRlcgoKICBvdXRwdXRzOgogIGV4ZWN1dGlvbl9jb3VudDogbnVsbAogIG1ldGFkYXRhOiB7fQotIGNlbGxfdHlwZTogY29kZQogIHNvdXJjZTogfCsyCiAgICBkaXNwbGF5KHsKICAgICAgICAndGV4dC94LXB5dGhvbic6ICdwcmludCgiSGVsbG8sIHdvcmxkISIpJywKICAgICAgICAndGV4dC94LWhhc2tlbGwnOiAnbWFpbiA9IHB1dFN0ckxuICJIZWxsbywgd29ybGQhIicsCiAgICB9LCByYXc9VHJ1ZSkKICBvdXRwdXRzOgogIC0gb3V0cHV0X3R5cGU6IGRpc3BsYXlfZGF0YQogICAgZGF0YToKICAgICAgdGV4dC94LWhhc2tlbGw6IHwrMgogICAgICAgIG1haW4gPSBwdXRTdHJMbiAiSGVsbG8sIHdvcmxkISIKICAgICAgdGV4dC94LXB5dGhvbjogfCsyCiAgICAgICAgcHJpbnQoIkhlbGxvLCB3b3JsZCEiKQogICAgbWV0YWRhdGE6IHt9CiAgZXhlY3V0aW9uX2NvdW50OiAyMgogIG1ldGFkYXRhOiB7fQotIGNlbGxfdHlwZTogY29kZQogIHNvdXJjZTogfCsyCiAgICBwcmludCgnQkVXQVJFOiBceDFiWzE7MzM7NDFtdWdseSBjb2xvcnNceDFiW20hJywgZmlsZT1zeXMuc3RkZXJyKQogIG91dHB1dHM6CiAgLSBvdXRwdXRfdHlwZTogc3RyZWFtCiAgICBuYW1lOiBzdGRlcnIKICAgIHRleHQ6IHwrMgogICAgICBCRVdBUkU6IFx1MDAxYlsxOzMzOzQxbXVnbHkgY29sb3JzXHUwMDFiW20hCiAgZXhlY3V0aW9uX2NvdW50OiAyMwogIG1ldGFkYXRhOiB7CiAgICAic2Nyb2xsZWQiOiB0cnVlCiAgfQptZXRhZGF0YTogewogICJrZXJuZWxzcGVjIjogewogICAiZGlzcGxheV9uYW1lIjogIlB5dGhvbiAzIiwKICAgImxhbmd1YWdlIjogInB5dGhvbiIsCiAgICJuYW1lIjogInB5dGhvbjMiCiAgfSwKICAibGFuZ3VhZ2VfaW5mbyI6IHsKICAgImNvZGVtaXJyb3JfbW9kZSI6IHsKICAgICJuYW1lIjogImlweXRob24iLAogICAgInZlcnNpb24iOiAzCiAgIH0sCiAgICJmaWxlX2V4dGVuc2lvbiI6ICIucHkiLAogICAibWltZXR5cGUiOiAidGV4dC94LXB5dGhvbiIsCiAgICJuYW1lIjogInB5dGhvbiIsCiAgICJuYmNvbnZlcnRfZXhwb3J0ZXIiOiAicHl0aG9uIiwKICAgInB5Z21lbnRzX2xleGVyIjogImlweXRob24zIiwKICAgInZlcnNpb24iOiAiMy42LjdyYzEiCiAgfQp9Cm5iZm9ybWF0OiA0Cm5iZm9ybWF0X21pbm9yOiAyCi4uLg==)

Possible changes:

* escape sequences in output should be replaced by the actual characters (even if non-printable)

* `nbformat` and `nbformat_minor` should probably go to the top of the file