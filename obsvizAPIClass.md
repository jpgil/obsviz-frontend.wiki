The purpose of this class is to abstract communication with the datasource DB. Any visualization must read from this class and react to its output. 

# obsvizAPI examples

## Binding 

`alma-mockup` for testing

`alma-antenna-solr` database

## Results examples

Given this query:
```javascript
api = obsvizAPI();
api.db_controller = almalogs_solrDB_mockup( 'http://localhost' );

api.query = {
  'ts_start' : '2017-06-01T00:00:00.000',
  'ts_end'   : '2017-06-01T23:59:59.999',
  'band'     : '3',  // Specific to ALMA observations
  'area' : [         // corners of a box in RA/Dec
    ('12:56:11.167', '-005.47.21.525'), 
    ('12:56:12.167', '-005.47.21.525'), 
    ('12:56:12.167', '-005.44.21.525'), 
    ('12:56:11.167', '-005.44.21.525')
  ]
};
```

The following are the expected results when queried over the mock-up object.
```javascript
console.log( api.count() );
// { 22512 }

console.log( api.count( { 'by': 'antenna' } ) );
// { 'DV01' : 12507, 'DV02' : 10005 }
```


# Main methods:

`expose_fields()`:
   returns a JSON with the available fields of the datasource