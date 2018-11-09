When YAML compatibility is not necessary, the format can be even more simplified:

```
nbformat: 4
nbformat_minor: 2
markdown
    This notebook is part of the `nbsphinx` documentation:
    http://nbsphinx.readthedocs.io/.
  metadata
    {
     "nbsphinx": "hidden"
    }
markdown
    # Code Cells
    
    ## Code, Output, Streams
    
    An empty code cell:
code
    
code


    # 2 empty lines before, 1 after

code 22
    display({
        'text/x-python': 'print("Hello, world!")',
        'text/x-haskell': 'main = putStrLn "Hello, world!"',
    }, raw=True)
  display_data
    text/x-haskell
      main = putStrLn "Hello, world!"
    text/x-python
      print("Hello, world!")
    metadata: {}
code 23
    print('BEWARE: \x1b[1;33;41mugly colors\x1b[m!', file=sys.stderr)
  stream stderr
    BEWARE: \u001b[1;33;41mugly colors\u001b[m!
  metadata
    {
     "scrolled": true
    }
metadata
  {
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
```