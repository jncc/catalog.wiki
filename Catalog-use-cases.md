# Principals
- The product is a physical element of data for example and s2 ard product or a wms layer
- A collection is a set of products and is not in itself an element of data

# Handling products that are a composition of other smaller products

Ie a wms layer for a collection of smaller products.

Example:

Scottish lidar data consists of: 
- A set of raw las files
- DSM and DTM 100 K tifs
- A uk wide dsm and wms layer

The data is dividid into collections of like products. 

scotland-gov-gi/lidar-1/processed/dsm  
scotland-gov-gi/lidar-1/processed/dsm/gridded/27700/100000  
scotland-gov-gi/lidar-1/processed/dtm  
scotland-gov-gi/lidar-1/processed/dtm/gridded/27700/100000  
scotland-gov-gi/lidar-1/raw/las/gridded/27700/1000  
