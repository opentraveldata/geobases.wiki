# Installation

You can install the project using easy_install:
```bash
$ sudo easy_install -U GeoBases
```

# Command line examples

Test the command line right away with:
```bash
$ GeoBase --fuzzy international --map
```

This should display a map containing points for each airport whose name contains _international_.

![map](https://raw.github.com/opentraveldata/geobases/public/examples/GeoBases-map-points.png)

A more programmer friendly usage would be:
```bash
$ GeoBase --near BOD --quiet --show name
Bordeaux-Mérignac
Bordeaux
Gare de Bordeaux-Saint-Jean
Libourne
Arcachon - La Teste-de-Buch
Arcachon
```
``--quiet`` gives you the CSV display, and you can control the output using ``--show``.
In this example, _BOD_ is the airport code for _Bordeaux_, so we are asking which point of reference are close to this airport.

If you want to learn more about the possibilities, use the learning mode:
```bash
$ GeoBase --ask
```

# Python examples

After installation, import the class and create the object:
```python
>>> from GeoBases import GeoBase
>>> g = GeoBase(data='ori_por', verbose=False)
```

Then you can have information access:
```python
>>> g.get('ORY', 'name')
'Paris-Orly'
```

Perform a geographical search:
```python
>>> sorted(g.findNearPoint((48.85, 2.35)))[0]  # Paris
(0.389, 'PAR')
```

Now you can read the [[Python examples]], the [[Command line examples]], or get to know more about the [[Data sources]]!