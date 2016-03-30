After updating the field mappings stored in the [es-whosonfirst-schema](https://github.com/whosonfirst/es-whosonfirst-schema) repo, you will need to update the **sky box** like this:

First, make sure you have the dependency [stream2es](https://github.com/elastic/stream2es) somewhere in your path (e.g., `/usr/local/bin`)

```
cd /usr/local/mapzen/es-whosonfirst-schema/
git pull
./bin/update-schema.sh boundaryissues
```
