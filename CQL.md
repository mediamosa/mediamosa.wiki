#CQL: Contextual Query Language
For complex searching within the asset metadata, MediaMosa supports CQL. 

The current release 3.6 and lower release of MediaMosa implements CQL 1.2, the 'info:srw/cql-context-set/1/,mediamosa-v1.1' context set. The current implementation in MediaMosa does not allow all options used in the default CQL context set, as CQL does allow own implementation.

CQL basic syntax:  
`index relation[/relation modifier, ...] term`  

Example:  
`dc.title any "foo"`  
`dc.title =/respectCase "foo"`  

## Relations
MediaMosa CQL supports most of the default CQL relations.

### Relation =
The '=' relation works the same as 'any' in the MediaMosa 1.1 context. 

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

By default the exact relation is (also) case insensitive (all relations are case insensitive). To force case sensitive exact search, use modifier 'respectCase':

`dc.identifier exact/respectCase "GT.000.567"`  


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

## Wildcard searching and masking

A single asterisk (*) is used to mask zero or more characters.  
A single question mark (?) is used to mask a single character, thus N consecutive question-marks means mask N characters.  
Carat/hat (^) is used as an anchor character for terms that are word lists, that is, where the relation is 'all' or 'any' or '==',  or 'adj'. It may not be used to anchor a string, that is, when the relation is 'exact' (string matches are, by default, anchored). It may occur at the beginning or end of a word (with no intervening space) to mean right or left anchored. "^" has no special meaning when it occurs within a word (not at the beginning or end) or string but must be escaped nevertheless.

Backslash '\\' is used to escape '*', '?', quote (") and '^' , as well as itself. Backslash not followed immediately by one of these characters is an error. 

`dc.title = s*d`  
Matches words that start with 's' and end in 'd'.  
`dc.title adj "*fish food*"`  
Matches a word that ends in fish, followed by a word that starts with food.  
`dc.title = c?t`  
Matches a three letter word that starts with c and ends in t.  
`dc.title adj "^cat in the hat"`  
Matches 'cat in the hat' where it is at the beginning of the field  
`dc.title any "^cat ^dog rat^"`  
Matches cat at the beginning, dog at the beginning or rat at the end  
`dc.title exact "\"Of Couse\", she said"`  
Escape internal double quotes within the term.  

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

## Sorting using CQL
Queries may include explicit information on how to sort the result set generated by the search. The sort specification is included at the end, and is separated by a 'sortBy' keyword.

`dc.title any fish sortBy mediamosa.created/sort.ascending`

Or sorting on filename;

`dc.title any fish sortBy mediamosa.filename/sort.ascending`
