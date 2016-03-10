#CQL: Contextual Query Language
For complex searching within the asset metadata, MediaMosa supports CQL. 

The current release 3.6 and lower release of MediaMosa implements CQL 1.2, the 'info:srw/cql-context-set/1/,mediamosa-v1.1' context set. The current implementation in MediaMosa does not allow all options used in the default CQL context set, as CQL does allow own implementation.

### Operator =

Examples:  
`asset.viewed = 4`  
_Recommended to use 'exact'_  
`dc.identifer = "gb 141 staff a-m"`  
_Recommended to use 'exact'_  
`dc.title = "lord of the rings"`  
_Recommended to use 'adj'_  
`dc.date = "2004 2006"`  
_Recommended to use 'within'_  