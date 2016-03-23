After updating the field mappings stored in the [es-whosonfirst-schema](https://github.com/whosonfirst/es-whosonfirst-schema) repo, you will need to update the **sky box** like this:

```
cd /usr/local/mapzen/es-whosonfirst-schema/
git pull
./bin/reload-schema.sh boundaryissues
cd /usr/local/mapzen/whosonfirst-www-boundaryissues/
sudo -u www-data ./ubuntu/setup-elasticsearch-index.sh
```