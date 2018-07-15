## Storage
* Storage List
  * GET http://phayao.bs.igridproject.info/api/storage
* Get Objects
  * GET http://phayao.bs.igridproject.info/api/storage/---storage_name--/objects
* Get Only Data
  * GET http://phayao.bs.igridproject.info/api/storage/example.env/objects?field=_data
## Objects
* Get Last Object
  * GET http://phayao.bs.igridproject.info/api/object/example.env
* Get Seq Object
  * GET http://phayao.bs.igridproject.info/api/object/example.env$[2]
* Get Image
  * GET http://phayao.bs.igridproject.info/api/object/example.rainradar.cei/data?filetype=jpg
