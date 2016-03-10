#CQL: Contextual Query Language
For complex searching within the asset metadata, MediaMosa supports CQL. 

The current release 3.6 and lower release of MediaMosa implements CQL 1.2, the 'info:srw/cql-context-set/1/,mediamosa-v1.1' context set. The current implementation in MediaMosa does not allow all options used in the default CQL context set, as CQL does allow own implementation.

CQL basic syntax:  
`index relation[/relation modifier, ...] term`  

Example:  
`dc.title any "foo"`  
`dc.title =/stem "foo"`  

## Relations
MediaMosa CQL supports most of the default CQL relations.

### Relation =
The '=' relation works the same as 'any' in the MediaMosa 1.2 context. 

`asset.viewed = 4`  
_Recommended to use 'exact'_  
`dc.identifier = "GT.000.567"`  
_Recommended to use 'exact' as = operator will break up the term like 'any' operator_  
`dc.title = "The empire strikes back"`  
_Recommended to use 'adj'_  
`dc.date = "2014 2016"`  
_Recommended to use 'within'_  

### Relation exact
This relation is used for exact equality matching. The term in the data is exactly equal to the term in the search.

`dc.identifier exact "GT.000.567"`  
Search for the string '"GT.000.567"' in the identifier index.  
`dc.date exact "2016-02-18"`  
Search for the given date.  
`asset.viewed exact 4`  
Search for number of views with exactly 4 views.  

### Relation adj
_alias ==_

This relation is used for phrase searches. All of the words in the search term must appear, and must be adjacent to each other in the record in the order of the search term.

`dc.title adj "The empire strikes back"`  
Search for the phrase 'The empire strikes back' somewhere in the title.  
`dc.description adj "red pencil"`  
Search for 'red' followed by 'pencil' in the description.  

### Relation any, all
These relations may be used when the term contains multiple items to indicate "all of these items" or "any of these items". These queries could be expressed using boolean AND and OR respectively.

`dc.title all "empire strikes "`  
Search for both 'empire' and 'strikes' in the title.  
`dc.description any "ubuntu debian"`  
Search for either 'ubuntu' or 'debian' in the description.  

### Relation <>
This relation means 'not equal to' and matches anything which is not exactly equal to the search term.

`dc.date <> 2016-01-01`  
Search for any date except the first of January, 2016.  
`dc.identifier <> "PK.OT.0005"`  
Search for any identifier which does not exactly match "PK.OT.0005".  

### Relations <, >, <=,>=
These relations retain their regular meanings as pertaining to ordered terms (less than, greater than, less than or equal to, greater than or equal to).

`dc.date > 2016-01-01`  
Search for dates after the 1st of January, 2016  
`asset.viewed < 4`  
Search for asset with lesser views than 4.  

## Relation modifiers

### ignoreCase, respectCase  
The server is instructed to either ignore or respect the case of the search term, rather than its default behavior (ignoreCase).

## Booleans

### AND
The combination of two sets of records with AND will result in the set of records that appear in both of the sets.

### OR 
The combination of two sets of records with OR will result in the set of records that appear in either or both of the sets. It is therefor inclusive OR, not exclusive OR.

### NOT
The combination of two sets of records with NOT will result in the set of records that appear in the left set, but not in the right hand set. It cannot be used as a unary operator.