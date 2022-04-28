## Console Command

***

This extension has command line for import available cities. currently only support indonesian cities.  

### List available city for import
##### will return available country ID, example : ID
- `php bin/magento customer-address:region-list`

### Import cities data
##### if **<country_ID>** is not specified, the module will import all available cities.
- `php bin/magento customer-address:region-import <country_ID>`

### Custom City Data
if you want create custom data for your purpose, inside this module has a csv file located at :
- `<module_root>/Files/ID.csv`
you can make a new file and make the data structure same as **ID.csv** ,  after that you can import the data using command line.

### for example
- add new file `<module_root>/Files/US.csv`, csv format must be exactly the same.
- import using command line, `php bin/magento customer-address:region-import US`
