![Abstract Layer Diagram shows internal infrastructure and open sources along with ORCID data connected to layer which in turn feeds dashboard  ](https://ukorcidsupport.jisc.ac.uk/wp-content/uploads/sites/23/2019/02/jisc-abstraction-figure-01.2.png)

![](https://blog.mimas.ac.uk/ukorcidsupport/wp-content/uploads/sites/23/2019/02/jisc-abstraction-figure-01.2.png)

https://blog.mimas.ac.uk/ukorcidsupport/wp-content/uploads/sites/23/2019/02/jisc-abstraction-figure-01.2.png

## Overview

The **J**isc **C**ommon **A**bstract **L**ayer (JCAL) allows interfaces to various parts of infrastructure without a need to define the exact nature of that underlying infrastructure. _Connectors_ mediate the abstract instructions of the JCAL with specific instances of infrastructure.

For example, the JCAL has a repository function set. An _eprints connector_ would interpret that funtion set into a series of calls to the eprints CRUD (or via a specific plugin) and return the expected responses

## JCAL Function sets

### Base level common functions

**_Exists_** (**Boolean**)
Checks that the piece of infrastructure is present

**_Connected_** (**Boolean**)
Checks that the piece of infrastructure is correctly connected

**_ReturnIDList(format)_** (**LIST**)
Returns a list of stored ORCID iD from the connected infrastructure in the requested format
Formats: CSV, XML, JSON


Query endpoint for a test Haplo instance: https://dev7a26.infomanaged.co.uk/api/demojisc-hackday/get-people-data

Rough JSON format for data requested:
```
// JCAL REQUESTS FROM SYSTEMS
person: {
    emailAddresses:
    names:
    institutions:
    orcid:
    orcidIsAuthenticated:
    repositoryId:
    crisId:
    studentRecordSystemId:
    // Used for matching in JCAL
    publishedWorks: [
        {
            title: 
            doi: 
            handle: 
            issn: 
            isbn: 
        }
    ]
}

// JCAL THEN COLLATES:
singleOrcid: {
    emailAddresses: [],
    names: [],
    institutions: [],
    repositoryId: [],
    crisIds: [],
    studentRecordSystemIds: [],
    authenticatedIn: [],
    scopusIds: [],
    // Used for matching in JCAL
    publishedWorks: [
        {
            title: 
            doi: 
            handle: 
            issn: 
            isbn: 
            pubmedID:
            pubmedCentralId:
        }
    ]
}
```

The following function sets are currently in development:

### Repository

### CRIS

### HR

**_ReturnDept(format)_** (**LIST**)
Returns a list of institutional organisational units from the connected infrastructure in the requested format
Formats: CSV, XML, JSON

Note - should HR include LDAP / AD or should that be separate??

### ORCID Reports


## JCAL Feature Set

JCAL is currently available as a RESTful interface and via ....


