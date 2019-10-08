## Creating a new SOLR core 

Do some command line steps:

```
# First create the directories for the new core
sudo mkdir -p /data/solr/data/biocache-reindex-2/data
# Copy the previous solrconfig, schema there
sudo cp -a /data/solr/data/biocache/conf/ /data/solr/data/biocache-reindex-2/conf
# Set the right perms
sudo chown -R solr:solr /data/solr/data/biocache-reindex-2/
```

Later you can add the core via the SOLR UI interface:

![adding-core](/AtlasOfLivingAustralia/documentation/wiki/img/adding-core.png)

## Swapping cores

When your data is ready (for instance after a BIE or biocache-cli offline re indexing), you can swan the cores to put the core in production:

![swap-cores](/AtlasOfLivingAustralia/documentation/wiki/img/swap-cores.png)

