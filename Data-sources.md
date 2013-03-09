From the Python API, you may load any data source embedded in the
project:
```python
>>> from GeoBases import GeoBase
>>> geo_o = GeoBase(data='ori_por', verbose=False)
```
From the command line:
```bash
$ GeoBase --base ori_por # the data source
```
You can provide other values for the *data* parameter. All data sources
are documented in a [single *YAML* file](https://github.com/opentraveldata/geobases/blob/public/GeoBases/DataSources/Sources.yaml):

-   *data="ori\_por"* will load a local version of [this
    file](https://github.com/opentraveldata/optd/raw/trunk/refdata/ORI/ori_por_public.csv),
    this is the most complete source for airports, use it!
-   *data="airports"* will use geonames as data source for airports
-   *data="stations"* will use RFF data, from [the open data
    website](http://www.data.gouv.fr), as data source for french train
    stations
-   *data="stations\_nls"* will use NLS nomenclature as data source for
    french train stations
-   *data="stations\_uic"* will use UIC nomenclature as data source for
    french train stations
-   *data="countries"* will load data on countries
-   *data="capitals"* will load data on countries capitals
-   *data="continents"* will load data on continents
-   *data="timezones"* will load data on timezones
-   *data="languages"* will load data on languages
-   *data="cities"* will load data on cities, extracted from geonames
-   *data="currencies"* will load data on currencies, extracted from
    wikipedia
-   *data="airlines"* will load data on airlines, extracted from [that
    file](https://raw.github.com/opentraveldata/optd/trunk/refdata/ORI/ori_airlines.csv)
-   *data="cabins"* will load data on cabins
-   *data="locales"* will load data on locales
-   *data="location\_types"* will load data on location types
-   *data="feature\_classes"* will load data on feature classes
-   *data="feature\_codes"* will load data on feature codes
-   *data="ori\_por\_non\_iata"* will load some non-iata data excluded
    from *ori\_por*
-   *data="geonames\_MC"* will load MC data of geonames
-   *data="geonames\_FR"* will load FR data of geonames
-   *data="postal\_codes\_MC"* will load MC postal codes data
-   *data="postal\_codes\_FR"* will load FR postal codes data
-   *data="feed"* will create an empty instance

All features are unaware of the underlying data, and are available as long as
the headers are properly set in the configuration file, or from the [Python API](https://geobases.readthedocs.org).
For geographical features, you have to name the latitude field ``lat``, and the
longitude field ``lng``.