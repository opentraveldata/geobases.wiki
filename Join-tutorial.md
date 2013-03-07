You can use join clauses between you different data sources.

Here is a concrete example. Suppose you have one file containing some points definition, like this:
```bash
$ cat data.csv
#id,lat,lng
p0,39,2.5
p1,41,2.6
p2,42,2.7
p3,43,2.8
```
The first thing we want to do is make ``data.csv`` a permanent data source of *GeoBase*. Easy! Just use the``admin`` mode as described in this page: [[Admin mode tutorial]].

Once you are done, you should be able to do this:
```bash
$ GeoBase --base mydata
```
Now let's suppose we have another file defining lines referring to the first file.
```bash
$ cat lines.csv
#id1,id2
p0,p1
p1,p2
p2,p3
```
We want to tell *GeoBase* that it should look for the keys *p0*, *p1* in the file *data.csv*, now a data source named *mydata*. This is when you define a join clause. We are going to review the different ways to do it.

# On the fly with the command line interface
If you are not all familiar with the definition of metadata with ``-i``, you may want to read [[Using your own data with GeoBases]] first.

The ``-i`` option lets you define the meaning of each field with the command line.
It has three arguments (in fact more, but here it does not matter):
```bash
$ cat lines.csv | GeoBase -i delimiter headers indexes
```
With:
* *delimiter* for, well, the column delimiter
* *headers* for column names separated by a '/'
* *indexes* for columns used for key generation, also separated by a '/'

In our case we can do:
```bash
$ cat lines.csv | GeoBase -i , origin/destination     
```
This will *name* the columns *origins* and *destination*, but will not tell *GeoBase* that these fields can be joined with another source.

Here is the real deal:
```bash
$ cat lines.csv | GeoBase -i , origin{mydata:name}/destination{mydata:name}
```
The syntax is *field{external source:external field}* for each column. The external source here is *mydata*, which we just defined, and here I suppose that *mydata* has a field *name* (it depends on what you gave with ``--admin`` as column names).

Now you can add ``--map`` and get a consistent map display. Since your element of the file ``lines.csv`` has no proper geocode, it will look in the join base for geocode and display lines between the geocodes found, thus giving the lines on the map.




