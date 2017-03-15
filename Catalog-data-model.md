The catalogue describes data **products** and **collections** of data products.

## collection
- `id` (UUID)
- `name` (String) The name of the collection. See naming convention. Names are unique within the set of collections. 
- `footprint` (Geometry) The area covered by the collection. For example, for some collections it may be appropriate to specify a UK bounding box. This doesn't imply that there is necessarily data for the entire UK.
- `metadata` (JSONB) The simple Topcat-compatible Gemini metadata document for the collection.


### name 
Naming convention as follows:  
project/productset/x/y/z/version

Where x/y/z are for product specific differentiation.
No version exists for the top level product. previous version would have vX attributed.
Version numbers start at 1 except in very special cases as these are all release products.

Ie  
Top level  
eodip/sentinel1/ard/backscatter  

Previous versions
eodip/sentinel1/ard/backscatter/v2  
eodip/sentinel1/ard/backscatter/v1  
NB previous data that is not retained should be removed from the catalog.

Examples
eodip/sentinel1/ard/backscatter  

scotland-gov-gi/lidar-1/processed/dsm  
scotland-gov-gi/lidar-1/processed/dsm/gridded/27700/100000  
scotland-gov-gi/lidar-1/processed/dtm  
scotland-gov-gi/lidar-1/processed/dtm/gridded/27700/100000  
scotland-gov-gi/lidar-1/raw/las/gridded/27700/1000  

## product
- `id` (UUID) - internally generated database id
- `name` - (String) The name of the product. For example, 'S1A_IW_GRDH_1SDH_20150506T101257_20150506T101327_005799_007748_866A'. The name is unique within the collection
- `collection_id` (UUID) The id of the product's associated collection. 
- `metadata` (JSONB) The simple Topcat-compatible Gemini metadata document for the product.
- `properties` (JSONB) The product-specific properties. For example, for a Sentinel-2 product the properties would be the data returned by the ESA portal at the time the product is downloaded.
- `data` (JSONB) The collection of locations of different representations of the data, e.g. S3 path, WMS url.
- `footprint` (Geometry) The most detailed geometry available that is covered by the product, for searching.

### properties
- any external id (various formats)

### data field
- groups - Collection of related data. Ie Infra red and visual bands for ard would be separate groups. Each group may have multiple available data types in it for example wms and files etc.
- groups - files - The file formats associated with this group ie s3, ftp etc
- groups - services - The services associated with this group ie wms, wfs etc
- each block provides information specific to the file or serivce. Descriptions and friendly names and user data for the product should not go here unless absolutely necessary. 

example format : [Example](https://raw.githubusercontent.com/jncc/catalog/master/Docs/data.json)

## product_lineage

## product_process_log

