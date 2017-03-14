The catalogue describes data **products** and **collections** of data products.

## product
- `id` (UUID) - internally generated database id
- `collection_id` (UUID) The id of the product's associated collection. 
- `metadata` (JSONB) The simple Topcat-compatible Gemini metadata document for the product.
- `properties` (JSONB) The product-specific properties. For example, for a Sentinel-2 product the properties would be the data returned by the ESA portal at the time the product is downloaded.
- `data` (JSONB) The collection of locations of different representations of the data, e.g. S3 path, WMS url.
- `footprint` (Geometry) The most detailed geometry available that is covered by the product, for searching.

### properties
- any external id (various formats)

## collection
- `id` (UUID)
- `name` (String) The name of the collection. For example, 'Sentinel-2 Raw', 'GB National Forest Inventory'
- `footprint` (Geometry) The area covered by the collection. For example, for some collections it may be appropriate to specify a UK bounding box. This doesn't imply that there is necessarily data for the entire UK.
- `metadata` (JSONB) The simple Topcat-compatible Gemini metadata document for the collection.
- `data` (JSONB) The collection of locations of different representations of the data at the collection level, 

### data field
- groups - Collection of related data. Ie Infra red and visual bands for ard would be separate groups. Each group may have multiple available data types in it for example wms and files etc.
- groups - files - The file formats associated with this group ie s3, ftp etc
- groups - services - The services associated with this group ie wms, wfs etc
- each block provides information specific to the file or serivce. Descriptions and friendly names and user data for the product should not go here unless absolutely necessary. 

example format : [Example](https://raw.githubusercontent.com/jncc/catalog/master/Docs/data.json)

## product_lineage

## product_process_log

