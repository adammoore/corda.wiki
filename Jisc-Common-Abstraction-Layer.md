![Abstract Layer Diagram shows internal infrastructure and open sources along with ORCID data connected to layer which in turn feeds dashboard  ](https://ukorcidsupport.jisc.ac.uk/wp-content/uploads/sites/23/2019/02/jisc-abstraction-figure-01.2.png)

![](https://blog.mimas.ac.uk/ukorcidsupport/wp-content/uploads/sites/23/2019/02/jisc-abstraction-figure-01.2.png)

https://blog.mimas.ac.uk/ukorcidsupport/wp-content/uploads/sites/23/2019/02/jisc-abstraction-figure-01.2.png

## Overview

The **J**isc **C**ommon **A**bstract **L**ayer (JCAL) allows interfaces to various parts of infrastructure without a need to define the exact nature of that underlying infrastructure. _Connectors_ mediate the abstract instructions of the JCAL with specific instances of infrastructure.

For example, the JCAL has a repository function set. An _eprints connector_ would interpret that funtion set into a series of calls to the eprints CRUD (or via a specific plugin) and return the expected responses

## JCAL Function sets

The following function sets are currently in development:

### Repository

### CRIS

### HR

## JCAL Feature Set

JCAL is currently available as a RESTful interface and via ....


