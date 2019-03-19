Introductions

### Review of [[Hackday outputs]]
Potential for updates to e.g. revise in light of outputs for schema rather than first pass JSON

https://github.com/ORCID/ORCID-Source/tree/master/orcid-model/src/main/resources/record_2.1 


### Discussion of need for a memory
It was obvious near the end of the hackday that the system would not be performant without some form of memory - taking the initial one stage real-time 

### [[Jake]] 
The system design proposed in the link above was overviewed and discussed...

It was noted that ElastcSearch was an index not a storage layer ( cache), even though it has been leveraged as such before and should have a proper storage underneath it.

General consensus was that the priority would be to develop a better understanding of the data and how to store and retrieve it via storage than to index and display it. 

### Relational model
In order to derive the best model for the data being passed around the sustem it was proposed to do some formal modelling 

- ERM was suggested as the main approach to the modelling process

- in preparation for and during the hack day we could look at deriving a model for producing the data / based on the ORCID schema and target sources for the Abstract Layer

### Real data processing
For the hack day in order to set up test systems we would be looking for volunteers to provide access to test data sets

### Provenance 
It was noted that it was important to ensure to surface the source of ORCID iD and any provenance (if availablr) e.g. 
`from CRIS (originally from CrossRef, metadata authenticated)`

### Going forwards

-Look for sources for test systems for Community Event

-Design Data model and abstraction

-Devise test protocols

-Stakeholders interactions