#CQL: Contextual Query Language
For complex searching within the asset metadata, MediaMosa supports CQL. 

The current release 3.6 and lower release of MediaMosa implements CQL 1.2, the 'info:srw/cql-context-set/1/,mediamosa-v1.1' context set. The current implementation in MediaMosa does not allow all options used in the default CQL context set, as CQL does allow own implementation.

## Operator =

Examples:  
`asset.viewed = 4`  
Recommended to use 'exact'  
`dc.identifer = "gb 141 staff a-m"`  
Recommended to use 'exact'  
`dc.title = "lord of the rings"`  
Recommended to use 'adj'  
`dc.date = "2004 2006"`  
Recommended to use 'within'  