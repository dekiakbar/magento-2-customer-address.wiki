## Installation

***
There are a few way to install this module on your magento website. but I recommend you to install using composer, since it will install required module automatically.

### Manual : Zip file
- Unzip the zip file in `app/code/Deki`
- Enable the module by running `php bin/magento module:enable Deki_CustomerAddress`
- Apply database updates by running `php bin/magento setup:upgrade`
- Flush the cache by running `php bin/magento cache:flush`

### Automatic : Composer (Recommended)
- Install the module composer by running `composer require deki/magento-2-customer-address`
- enable the module by running `php bin/magento module:enable Deki_CustomerAddress`
- apply database updates by running `php bin/magento setup:upgrade`
- Flush the cache by running `php bin/magento cache:flush`

