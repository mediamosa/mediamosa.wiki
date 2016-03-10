#Apache Solr

MediaMosa has an integrated support for Apache Solr. You can enable Apache Solr searching by enabling the Apache Solr search module in MediaMosa. Once enabled, setup the Solr connection information under MediaMosa configuration (_/admin/mediamosa/config/solr_). Any existing assets will require indexation into Solr, click on the 'indexer' tab (_/admin/mediamosa/config/solr/indexer_)to start indexing the assets. Depending on the size of your database, these assets will be indexed automatically on the background. The status of the queue can be viewed on the MediaMosa status page.

Once setup and indexed, switch the default search engine (MySQL) to Apache Solr. The setting for the search engine choice can be found under MediaMosa configuration, section 'Miscellaneous'. 
