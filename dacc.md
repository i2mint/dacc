> built 2026-12-24 01:04 UTC from 34a8892 (master) · dacc 0.0.3. Details: build_info.json

# index.html.md

# dacc

A declarative approach to data access object construction

The idea is to be able to specify a DAG (Directed Acyclic Graph) of data
dependencies, and only have to retrieve or compute datas as they are needed.

This is an older solution, that will soon be replaced with a more modern approach,
involving properties and cached_properties…

## Example

Here is a full example of usage. The visitor id, IP addresses and coordinates shown are made up.

Here we tap into some website visitor data (in mongoDB) that has IP addresses for every visit,
and use those to get approximate geo-coordinates for the visit.

```python
from ut.util.data_flow import DataFlow
from pymongo import MongoClient
import pygeoip
from pandas import DataFrame
from collections import Counter


traj_names = {
    'ip': 'IP',
    'date': 'date'
}

event_names = {
    'audience_volume': 'audience_volume',
    'broadcast_population_range': 'broadcast_population_range',
    'broadcast_hard_radius': 'broadcast_hard_radius'
}

ip_geo_data_filepath = '~/Data/geo/geoip/GeoLiteCity.dat'  # GeoIP.dat?

traj_mongo_db = 'fuak'
traj_mongo_collection = 'visits'

gi = pygeoip.GeoIP(ip_geo_data_filepath)

def get_location_info(ip):
    geo = gi.record_by_addr(ip)
    return {'lat': geo.get('latitude'),
            'lon': geo.get('longitude')}

ip_2_latlon = get_location_info
traj_data = MongoClient()[traj_mongo_db][traj_mongo_collection]

class TrajFeatBuilder(DataFlow):
    def __init__(self, ip_geo_data_filepath=ip_geo_data_filepath, **kwargs):
        params = dict()
        params['data_dependencies'] = {
            'ip_list': ['visitor_id'], 
            'ip_counts': ['ip_list'], 
            'latlon_counts': ['ip_counts']
        }
        params['data_makers'] = {k: params[k] for k in params['data_dependencies'].keys() if k in params.keys()}
        kwargs = dict(kwargs, **params)
        super(TrajFeatBuilder, self).__init__(**kwargs)

        self.ip_2_latlon = get_location_info
        self.traj_data = MongoClient()[traj_mongo_db][traj_mongo_collection]

    def get_features(self, **kwargs):
        visitor_id = kwargs.get('visitor_id', None)

        if visitor_id:
            ip_counts = self._ip_list_to_ip_counts(ip_list=self._visitor_id_to_ip_list(visitor_id=visitor_id))
            # ip_counts = self._visitor_id_to_ip_list(visitor_id=visitor_id)
            # ip_counts = Counter([x['ip'] for x in self.traj_data.find({'visitor_id': visitor_id},
            #                                                           fields={'_id': False, 'ip': True})])
            if len(ip_counts) == 0:
                return None
            else:
                location_counts = DataFrame(map(self.ip_2_latlon, ip_counts.keys()))
                location_counts['count'] = ip_counts.values()
                return {'visitor_id': visitor_id, 'location_counts': self._ip_counts_to_latlon_counts(ip_counts)}
        else:
            raise ValueError('Unknown traj format (should be a visitor_id)')

    def ip_list(self, visitor_id, **kwargs):
        return [x['ip'] for x in self.traj_data.find({'visitor_id': visitor_id},
                                                     fields={'_id': False, 'ip': True})]

    def ip_counts(self, ip_list, **kwargs):
        return Counter(ip_list)

    def latlon_counts(self, ip_counts, **kwargs):
        latlon_counts = DataFrame(map(self.ip_2_latlon, ip_counts.keys()))
        latlon_counts['count'] = ip_counts.values()
        return latlon_counts


```

Make the object:

```python
dflow = TrajFeatBuilder(verbose_level=10)

```

Get an `ip_list` for a given visitor

```python
dflow.get_data('ip_list', visitor_id='200001010000000000000001')
```

```default
['198.51.100.20',
 '198.51.100.20',
 '192.0.2.10',
 '192.0.2.10',
 '192.0.2.10',
 '192.0.2.10',
 '192.0.2.10',
 '192.0.2.10',
 '192.0.2.10',
 '192.0.2.10',
 '192.0.2.10',
 '192.0.2.10',
 '192.0.2.10',
 '192.0.2.10',
 '198.51.100.21',
 '198.51.100.20',
 '198.51.100.20',
 '198.51.100.20',
 '198.51.100.20',
 '198.51.100.20',
 '198.51.100.20',
 '198.51.100.20']
```

Get a count of the locations coordinates where visitor was present.

```python
dflow.get_data('latlon_counts', visitor_id='200001010000000000000001')
```

|    |   lat |   lon |   count |
|----|-------|-------|---------|
|  0 |  10.5 |   5.5 |       1 |
|  1 |  10   |   5   |      12 |
|  2 |  10.5 |   5.5 |       9 |


# api.html.md

# API reference

| [`dacc`](_autosummary/dacc.html.md#module-dacc)   |    |
|---------------------------------------------------------------------|----|


# _autosummary/dacc.html.md

# dacc

### Functions

| [`ascertain_list`](_autosummary/dacc.html.md#dacc.ascertain_list)(x)                          | ascertain_list(x) blah blah returns [x] if x is not already a list, and x itself if it's already a list Use: This is useful when a function expects a list, but you want to also input a single element without putting this this element in a list   |
|---------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`get_subdict_and_remainder`](_autosummary/dacc.html.md#dacc.get_subdict_and_remainder)(d, list_of_keys) |                                                                                                                                                                                                                                                       |
| `has_non_callable_attr`(obj, attr)                                                          |                                                                                                                                                                                                                                                       |

### Classes

| [`DataFlow`](_autosummary/dacc.html.md#dacc.DataFlow)(\*\*kwargs)   | DataFlow is a framework to pipeline data processes.   |
|-------------------------------------------------------------------------|-------------------------------------------------------|

### *class* dacc.DataFlow(\*\*kwargs)

Bases: [`object`](https://docs.python.org/3/builtins/functions.html#object)

DataFlow is a framework to pipeline data processes.

### dacc.ascertain_list(x)

ascertain_list(x) blah blah returns [x] if x is not already a list, and x itself if it’s already a list
Use: This is useful when a function expects a list, but you want to also input a single element without putting this
this element in a list

### dacc.get_subdict_and_remainder(d, list_of_keys)

* **Parameters:**
  * **d** – dict
  * **subset_of_keys** – list of keys
* **Returns:**
  the subset of key:value pairs of d where key is in list_of_keys


# about-this-build.html.md

# About this build

This documentation was built on **2026-12-24 01:04 UTC** from commit 34a8892 on branch master, for **dacc 0.0.3** (from pyproject.toml).

#### NOTE
Nothing suggests a mismatch: the tree was clean at the commit above, and the documented version is the one on PyPI.

## Source

|                     |                                          |
|---------------------|------------------------------------------|
| Commit              | 34a8892de0e98890914f253b945f19dc6da8460b |
| Branch              | master                                   |
| Tags at this commit | 0.0.3                                    |
| Working tree        | clean                                    |
| Remote              | https://github.com/i2mint/dacc           |

## Continuous integration

|              |                                                                               |
|--------------|-------------------------------------------------------------------------------|
| Repository   | i2mint/dacc                                                                   |
| Run          | 51478699875                                                                   |
| Ref          | refs/heads/master                                                             |
| Event commit | 71f4d2ec99409c70f3211bf6b28c429bba1a9351 (in the history of the built commit) |

## Tools

|          |         |
|----------|---------|
| epythet  | 0.2.32  |
| Sphinx   | 9.1.1   |
| docutils | 0.22.4  |
| Python   | 3.12.16 |

## Configuration as resolved

|               |                           |
|---------------|---------------------------|
| theme         | auto (Sphinx theme furo)  |
| accent        | #903a03                   |
| api_generator | autosummary               |
| ignore        | tests/, scrap/, examples/ |
| agent_outputs | true                      |
| aggregates    | md                        |
| ai_artifacts  | true                      |

## Package on PyPI

Latest release: 0.0.3, the same as the documented version.

## Reproduce

```bash
git clone https://github.com/i2mint/dacc && cd dacc
git checkout 34a8892de0e98890914f253b945f19dc6da8460b
pip install "epythet==0.2.32"
epythet quickstart . --ignore tests/ scrap/ examples/
```

The same data, for machines: build_info.json (schema version 1).


