### Documentation sketches on obsviz-frontend
This set of tools requires obsviz-backend, otherwise use the obsvizAPI Mock Up to have sample date.

*Note: I'm still creating the barebones for this library -- jpgil 2017-07-19*

## Main classes
[obsvizAPI]

## obsvizAPI
The purpose of this class is to abstract communication with the datasource DB. Any visualization must read from this class and react to its output. For example:

```javascript
api = obsvizAPI()
api.set_datasource("alma-logs-solrDB")

result = api.query(
{ 'filters':
  {
    'ts_start' : '2017-06-01T00:00:00.000',
    'ts_end'   : '2017-06-01T23:59:59.999',
    'band'     : '3',  // Specific to ALMA observations
    'area' : [  // corners of a box in RA/Dec
      ('12:56:11.167', '-005.47.21.525'), 
      ('12:56:12.167', '-005.47.21.525'), 
      ('12:56:12.167', '-005.44.21.525'), 
      ('12:56:11.167', '-005.44.21.525')]
  },
  'fields': [ 'antenna' ],
  'aggregation': 'count'
}
)
```

```javascript
console.log(result)
{ '22512' }
```

### Main methods:

`expose_fields()`:
   returns a JSON with the available fields of the datasource