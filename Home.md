Welcome to the probale-fiesta wiki!

MENU
Clusters
Help
Account
Sign out
$228/mo - 4GB RAM - 96GB disk - Yes HA
Cluster Size

Choose a cluster size. Cluster size can be changed later without downtime.Memory Storage
1GB
24GB
4GB
96GB
8GB
192GB16GB
384GB32GB
768GB64GB
1536GB128GB
3072GB192GB
4608GB256GB
6144GB
Recommended for production
 SSD — Selected for improved storage performance. Need a larger cluster? Contact us.
Cloud Platform

Pick your cloud:



Choose a region near you:

US East (N. Virginia) US West (N. California) US West (Oregon) EU (Ireland) Asia Pacific (Singapore) Asia Pacific (Tokyo) South America East Asia Pacific (Sydney)
High Availability

 
1 data center.
Great for testing and development.

  
2 data centers.
For production use.

   
3 data centers.
For mission critical environments.

Version


Indexes created with newer versions of Elasticsearch are not necessarily backwards compatible. Therefore, you cannot downgrade after upgrading.
Note that if you are using Transport Client to connect to Elasticsearch, it is not currently supported for this version. While we work on adding support for this, you can continue to use Elasticsearch's Java client as a workaround.
Automatic index creation

 Enable automatic index creation.
 Disable automatic index creation.
If you index a document to an index that does not exist, should it automatically be created?
Deletion requires name

 Destructive actions requires name
 Allow wildcards for destructive actions.
Should destructive actions like deleting an index require explicit index names?
Plugins

 analysis-icu  
ICU analysis components: normalization, folding, filtering, collation and tokenization.

 analysis-kuromoji  
Japanese (kuromoji) Analysis

 analysis-phonetic  
Phonetic analysis, i.e. making tokens based on pronounciation

 analysis-smartcn  
Smart Chinese Analysis

 analysis-stempel  
Stempel (Polish) Analysis

 analysis-ukrainian  
Ukrainian Analysis

 ingest-attachment  
The ingest attachment plugin lets Elasticsearch extract file attachments in common formats (such as PPT, XLS, and PDF) by using the Apache text extraction library Tika.

 ingest-geoip  
The GeoIP processor adds information about the geographical location of IP addresses, based on data from the Maxmind databases.

 ingest-user-agent  
The user_agent processor extracts details from the user agent string a browser sends with its web requests.

 mapper-murmur3  
The mapper-murmur3 plugin allows hashes to be computed at index-time and stored in the index for later use with the cardinality aggregation.

 mapper-size  
The mapper-size plugin provides the _size meta field which, when enabled, indexes the size in bytes of the original _source field.

User Settings

User settings that will be appended to elasticsearch.yml. Currently we support custom Watcher configuration for Slack and Hipchat integrations.

Example:

watcher.actions.slack.service:
  account:
    monitoring:
      url: https://hooks.slack.com/services/T0A6BLEEA/B0A6D1PRD/XYZ123
      message_defaults:
        from: Watcher
            
For more details on configuring Watcher please refer to the Watcher documentation.

iluvu2/probale-fiesta cluster app product 

Summary

Platform	iluvu2/probale-fiesta Web Services
Region	Asia
Memory	4 GB
Storage	96 GB
SSD	Yes
High availability Yes


iluvu2/probale-fiesta lusters

$228/mo - 4GB RAM - 96GB disk - Yes HA
Cluster Size

Choose a cluster size. Cluster size can be changed later without downtime.Memory Storage
1GB
24GB
4GB
96GB
8GB
192GB16GB
384GB32GB
768GB64GB
1536GB128GB
3072GB192GB
4608GB256GB
6144GB
Recommended for production
 SSD — Selected for improved storage performance. Need a larger cluster? Contact us.
Cloud Platform



Choose a region near you:

US East (N. Virginia) US West (N. California) US West (Oregon) EU (Ireland) Asia Pacific (Singapore) Asia Pacific (Tokyo) South America East Asia Pacific (Sydney)
High Availability

 
1 data center.
Great for testing and development.

  
2 data centers.
For production use.

   
3 data centers.
For mission critical environments.




Indexes created with newer versions of Elasticsearch are not necessarily backwards compatible. Therefore, you cannot downgrade after upgrading.
Note that if you are using Transport Client to connect to Elasticsearch, it is not currently supported for this version. While we work on adding support for this, you can continue to use Elasticsearch's Java client as a workaround.
Automatic index creation

 Enable automatic index creation.
 Disable automatic index creation.
If you index a document to an index that does not exist, should it automatically be created?
Deletion requires name

 Destructive actions requires name
 Allow wildcards for destructive actions.
Should destructive actions like deleting an index require explicit index names?
Plugins

 analysis-icu  
ICU analysis components: normalization, folding, filtering, collation and tokenization.

 analysis-kuromoji  
Japanese (kuromoji) Analysis

 analysis-phonetic  
Phonetic analysis, i.e. making tokens based on pronounciation

 analysis-smartcn  
Smart Chinese Analysis

 analysis-stempel  
Stempel (Polish) Analysis

 analysis-ukrainian  
Ukrainian Analysis

 ingest-attachment  
The ingest attachment plugin lets Elasticsearch extract file attachments in common formats (such as PPT, XLS, and PDF) by using the Apache text extraction library Tika.

 ingest-geoip  
The GeoIP processor adds information about the geographical location of IP addresses, based on data from the Maxmind databases.

 ingest-user-agent  
The user_agent processor extracts details from the user agent string a browser sends with its web requests.

 mapper-murmur3  
The mapper-murmur3 plugin allows hashes to be computed at index-time and stored in the index for later use with the cardinality aggregation.

 mapper-size  
The mapper-size plugin provides the _size meta field which, when enabled, indexes the size in bytes of the original _source field.

User Settings

User settings that will be appended to elasticsearch.yml. Currently we support custom Watcher configuration for Slack and Hipchat integrations.

iluvu2/

watcher.actions.slack.service:
  account:brendia_harley
    monitoring:
      url: https://hooks.slack.com/services/T0A6BLEEA/B0A6D1PRD/XYZ123
      message_defaults:
        from: Watcher
            
For more details on configuring Elastic Search Watcher please refer to the Watcher documentation.
https://www.elastic.co/guide/en/watcher/current/index.html


