# EBD: Database Specification Component

> Project vision.

## A4: Conceptual Data Model

> Brief presentation of the artefact goals.

### 1. Class diagram

> UML class diagram containing the classes, associations, multiplicity and roles.  
> For each class, the attributes, associations and constraints are included in the class diagram.

![Database2](uploads/9eb1c341a69efb44df52d6e08cdd53ab/Database2.png)
## 2. Additional Business Rules
1. Password must have at least 8 characters and contain 1 uppercase 1, lowercase and 1 number 
2. The added bid must be at least 'minBidDiff' greater than the previous one and its date must be later than the previous bid of that auction.
3. The autenticated user can only give one review per auction that he/she has won.
4. The autenticated user can only give one report per auction.


---


## A5: Relational Schema, validation and schema refinement

> Brief presentation of the artefact goals.

## 1. Relational Schema


| Relation reference | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R01                | Admin(__id__, firstName NN, lastName NN, username UK NN, password NN, email UK NN, photo, description, contact)                     |
| R02                | AuthenticatedUser(__id__, firstName NN, lastName NN, username UK NN, password NN, email UK NN, photo, description, contact, balance NN CK balance>0)
| R03                | Report(__id__,text NN,date NN, reportStateID -> ReportState NN, reported -> AuthenticatedUser, reporter -> AuthenticatedUser)
| R04                | Auction(__id__, name NN, startDate NN, startPrice CK startPrice>=0 NN, currentPrice, lastBidDate,minBidDif CK minBid>=0,photo,description, CK currentPrice>= startPrice,CK lastBidDate>= startDate,ownerID ->AuthenticatedUser NN,categoryID -> Category,ManufactorId->Manufactor,endDate,winnerId->AuthenticatedUser)
| R05                | Review (__id__, reviewerID -> AuthenticatedUser NN, reviewedID -> AuthenticatedUser NN,date NN DF Today, comment,rating NN CK 0<=rating<=5 ) 
| R06                | Category(__id__, name UK NN) |
| R07                | Manufactor (__id__,name UK NN ) | 
| R08                | Notification (__id__, text NN, date NN DF Today ) |
| R09                | Bid (__id__,userID -> AuthenticatedUser NN, auctionID-> Auction NN, value NN CK value>=0, date NN DF Today) |
| R10                | Follow( __auctionID__ -> Auction,__user__ ->AuthenticatedUser) |
| R11                | ReportState(__id__,state UK NN)
| R12                | Message(__id__,authenticatedUserId -> AuthenticatedUser NN, auctionId -> Auction NN, text NN, date NN)
| R13                | Notification(__id__,date NN,beenRead DEFAULT False)
| R14                | BidNotification(__notificationId__->Notification,bidId->Bid)
| R15                | AuctionEndingNotification(__notificationId__->Notification,auctionId->Auction)
| R16                | AuctionEndedNotification(__notificationId__->Notification,auctionId->Auction)
| R17                | AuctionCanceledNotification(__notificationId__->Notification,auctionId->Auction)
| R18                | AuthenticatedUserNotification(__notificationId__->Notification,__authenticatedUserId__->AuthenticatedUser)

### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| Today	      | DATE DEFAULT CURRENT_DATE      |


### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

| **TABLE R01**   | Admin               |
| --------------  | ---                |
| **Keys**        | { id }, {username}, { email }  |
| **Functional Dependencies:** |       |
| FD0101          | id → {firstName, lastName, username, password, email, photo, description, contact } |
| FD0102          | username → {id,firstName, lastName, password, email, photo, description, contact } |
| FD0103          | email → {id, firstName, lastName,username, password, photo, description, contact} |
| ...             | ...                |
| **NORMAL FORM** | BCNF               |

| **TABLE R02**   | AuthenticatedUser  |
| --------------  | ---                |
| **Keys**        | { id }, {username}, { email }  |
| **Functional Dependencies:** |       |
| FD0101          | id → {firstName, lastName, username, password, email, photo, description, contact, balance } |
| FD0102          | username → {id,firstName, lastName, password, email, photo, description, contact, balance } |
| FD0103          | email → {id, firstName, lastName,username, password, photo, description, contact, balance } |
| ...             | ...                |
| **NORMAL FORM** | BCNF               |

| **TABLE R03**   | Report  |
| --------------  | ---                |
| **Keys**        | { id }  |
| **Functional Dependencies:** |       |
| FD0101          |       id →  {text NN,date NN, reportStateID, reported, reporter}          |
| ...             | ...                |
| **NORMAL FORM** | BCNF               |

| **TABLE R04**   | Auction  |
| --------------  | ---                |
| **Keys**        | { id }  |
| **Functional Dependencies:** |       |
| FD0101          |       id →  {name, startDate, startPrice, currentPrice, lastBidDate, minBidDif, photo, description,ownerID,categoryID, ManufactorId, endDate,winnerId}          |
| ...             | ...                |
| **NORMAL FORM** | BCNF               |

| **TABLE R05**   | Review  |
| --------------  | ---                |
| **Keys**        | { id }  |
| **Functional Dependencies:** |       |
| FD0101          |       id → {reviewerID, reviewedID, date, comment, rating}|
| ...             | ...                |
| **NORMAL FORM** | BCNF               |

| **TABLE R06**   | Category  |
| --------------  | ---                |
| **Keys**        | { id } , {name} |
| **Functional Dependencies:** |       |
| FD0101          |       id → {name}  |
| FD0102          |       name → {o}  |
| ...             | ...                |
| **NORMAL FORM** | BCNF               |

| **TABLE R07**   | Manufactor               |
| --------------  | ---                |
| **Keys**        | { id }, { name }   |
| **Functional Dependencies:**|        |
| FD0701          | id → {name}        |
| FD0702          | name → {id} |
| **NORMAL FORM** | BCNF               |

| **TABLE R08**   | Notification               |
| --------------  | ---                |
| **Keys**        | { id }             |
| **Functional Dependencies:**|        |
| FD0801          | id → {text, date, beenRead}  |
| **NORMAL FORM** | BCNF               |

| **TABLE R09**   | Bid               |
| --------------  | ---                |
| **Keys**        | { id }             |
| **Functional Dependencies:**|        |
| FD0901          | id → {userID, auctionID, value, date}  |
| **NORMAL FORM** | BCNF               |

| **TABLE R10**   | Follow               |
| --------------  | ---                |
| **Keys**        | {auctionID}, {user}|
| **Functional Dependencies:**|        |
| FD1001          | auctionID → {user}  |
| FD1002          | user → {auctionID}  |
| **NORMAL FORM** | BCNF               |

| **TABLE R11**   | ReportState               |
| --------------  | ---                |
| **Keys**        | { id}, {state}    |
| **Functional Dependencies:**|        |
| FD1101          | id → {state}      |
| FD1102          | state → {id}      |
| **NORMAL FORM** | BCNF               |

| **TABLE R12**   | Message          |
| --------------  | ---                |
| **Keys**        | { id}            |
| **Functional Dependencies:**|        |
| FD1201          | id → {authenticatedUserId, auctionId, text, date}      |
| **NORMAL FORM** | BCNF               |


| **TABLE R13**   | Message          |
| --------------  | ---                |
| **Keys**        | { id}            |
| **Functional Dependencies:**|        |
| FD1301          | id → {authenticatedUserId, auctionId, text, date}      |
| **NORMAL FORM** | BCNF               |


| **TABLE R14**   | BidNotification               |
| --------------  | ---                |
| **Keys**        | { notificationId}              |
| **Functional Dependencies:**|        |
| FD01401          | notificationId → {bidId}  |
| **NORMAL FORM** | BCNF               |

| **TABLE R15**   | AuctionEndingNotification |
| --------------  | ---                |
| **Keys**        | { notificationId}              |
| **Functional Dependencies:**|        |
| FD01501          | notificationId → {auctionId}  |
| **NORMAL FORM** | BCNF               |

| **TABLE R16**   | AuctionEndedNotification |
| --------------  | ---                |
| **Keys**        | { notificationId}              |
| **Functional Dependencies:**|        |
| FD01601          | notificationId → {auctionId}  |
| **NORMAL FORM** | BCNF               |

| **TABLE R17**   | AuctionCanceledNotification |
| --------------  | ---                |
| **Keys**        | { notificationId}              |
| **Functional Dependencies:**|        |
| FD01701          | notificationId → {auctionId}  |
| **NORMAL FORM** | BCNF               |

| **TABLE R18**   | AuthenticatedUserNotification |
| --------------  | ---                |
| **Keys**        | { notificationId},{authenticatedUserId}              |
| **Functional Dependencies:**|        |
| FD01801          | notificationId → {authenticatedUserId}  |
| FD01802          | authenticatedUserIdnotificationId → {authenticatedUserId}  |
| **NORMAL FORM** | BCNF               |

---


## A6: Indexes, triggers, transactions and database population

> Brief presentation of the artefact goals.

### 1. Database Workload
 
> A study of the predicted system load (database load).
> Estimate of tuples at each relation.

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| R01                | Table1        | units|dozens|hundreds|etc | order per time |
| R02                | Table2        | units|dozens|hundreds|etc | dozens per month |
| R03                | Table3        | units|dozens|hundreds|etc | hundreds per day |
| R04                | Table4        | units|dozens|hundreds|etc | no growth |


### 2. Proposed Indices

#### 2.1. Performance Indices
 
> Indices proposed to improve performance of the identified queries.

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Cardinality**     | Attribute cardinality: low/medium/high |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`                                                  ||


#### 2.2. Full-text Search Indices 

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.  

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`                                                  ||


### 3. Triggers
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  

| **Trigger**      | TRIGGER01                              |
| ---              | ---                                    |
| **Description**  | Trigger description, including reference to the business rules involved |
| `SQL code`                                             ||

### 4. Transactions
 
> Transactions needed to assure the integrity of the data.  

| SQL Reference   | Transaction Name                    |
| --------------- | ----------------------------------- |
| Justification   | Justification for the transaction.  |
| Isolation level | Isolation level of the transaction. |
| `Complete SQL Code`                                   ||


## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
> 
> The database creation script and the population script should be presented as separate elements.
> The creation script includes the code necessary to build (and rebuild) the database.
> The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

> The complete database creation must be included here and also as a script in the repository.

### A.2. Database population

> Only a sample of the database population script may be included here, e.g. the first 10 lines. The full script must be available in the repository.

---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUP2211, 03/10/2022
 
* Afonso Baldo, up202004598@edu.fe.up.pt 
* João Reis, up202007227@edu.fe.up.pt
* Pedro Gomes, up202006322@edu.fe.up.pt
* Rui Pires, up202008252@edu.fe.up.pt