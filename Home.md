For and example on how to use meshdiff, install all required components (see README.md in the repository), copy 01.STLObject.stl and 02.topography.raw.txt from the wiki, and execute the following from the command line:

```bash
python app.py 02.topography.raw.txt 01.STLObject.stl output.stl -10 60
```

The [original object](../data/01.STLObject.stl):

[[images/01.STLObject.png]]


The [topography](../data/02.topography.raw.txt) (image shown after [removing points](../data/03.topography.clean.stl) out of the range [-10, 60] in Z):

[[images/03.topography.clean.png]]

Resulting [difference](../data/04.difference.stl) between the topography and the original object:

[[images/04.difference.png]]

