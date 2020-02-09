This is a back end data system designed to deliver, at scale and volume, information to drive the phylogeny explorer application.

The data has some interesting characteristics.

1 mutation rate slow relative to query - delta:query ratio approaches 0 
1 graph structure - the overall shape is that of a graph
1 graph-directed inheritance - normalized attributes apply to children
1 normalized storage - each attribute is represented only change points in canonical data
1 highly denormalized delivery - delivered entry records have all attributes relevant represented

There are several types of query that we have identified we will need to serve

# Clade Entry - retrieval of a particular clade entry.  Dozens of times at page load, second-by-second during exploration
# Text Search index
## Attribute names - the process of finding attributes to use for other searches
### Autocomplete support - performant text substring searching - 100ms @ 95% peak active user load.
## Clade names
### Autocomplete support - performant text substring searching - 100ms @ 95% peak active user load.
## Description text
### more of a 'help us find things by description' that has a search result page
# Graph search index
## retrieval of clade entries based on their relationship
