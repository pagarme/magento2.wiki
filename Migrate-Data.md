# Upgrade to Pagar.me from Mundipagg

## Updating module

Install **Pagar.me** module:
```
composer require pagarme/magento2
```
 
Remove **Mundipagg** module:
```
composer remove mundipagg/mundipagg-magento2-module
```

Update dependencies:
```
composer update
```

Update **Magento 2**:
```
./bin/magento setup:upgrade
./bin/magento setup:di:compile
```

## Migrating data

#### List data from **Mundipagg** module:
```
php vendor/pagarme/magento2/Setup/MigrateData.php
```
![List](https://i.imgur.com/Pzi7Ohj.jpg)

#### Execute data migration to **Pagar.me** module: 
``` 
php vendor/pagarme/magento2/Setup/MigrateData.php execute 
``` 
![Execute](https://i.imgur.com/9sCPktz.jpg)

### Options 
#### Migrating groups of tables:
```
php vendor/pagarme/magento2/Setup/MigrateData.php execute group=config
```
![Execute Group](https://i.imgur.com/MLDNWZz.png)

Parameter "**group**" accepts four inputs:
- **config:** only configuration info
- **card:** cards and customers info
- **order:** orders, charges and transactions info
- **recurrence:** recurrence products, subscriptions and charges

#### Migrating with limit of rows:
```
php vendor/pagarme/magento2/Setup/MigrateData.php execute limit=10K
```
![Execute Limit](https://i.imgur.com/u45liOl.png)

Parameter "**limit**" accepts numbers as followed examples:
- **500:** limits to 500 rows
- **10k:** limits to 10,000 rows
- **2M:** limits to 2,000,000 rows 

## Refreshing the Magento 2

Refresh indexes and cache:
```
./bin/magento indexer:reindex
./bin/magento cache:flush
```

## Troubleshooting
All output from `MigrateData.php` operations are saved to file:
```
var/log/Pagarme_Migration.log 
```