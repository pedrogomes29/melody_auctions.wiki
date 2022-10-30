# EBD: Database Specification Component

> Project vision.

## A4: Conceptual Data Model

> This artefact is the basic architecture model of the data base, which we will follow while developing the project.

### 1. Class diagram

> UML class diagram containing the classes, associations, multiplicity and roles.  
> For each class, the attributes, associations and constraints are included in the class diagram.

![Database](uploads/dabc33b0641a907b15b4dc080d75deee/Database2.png)

## 2. Additional Business Rules
1. Password must have at least 8 characters and contain 1 uppercase 1, lowercase and 1 number 
2. The added bid must be at least 'minBidDiff' greater than the previous one and its date must be later than the previous bid of that auction.
3. The autenticated user can only give one review per auction that he/she has won.
4. The autenticated user can only give one report to a user.


---


## A5: Relational Schema, validation and schema refinement

> This artefact contains the relational schema, as well as the dependencies induced by it and other factors which will be important for us to understand the impact of fields and its changes in the database

## 1. Relational Schema


| Relation reference | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R01                | admin(<ins>id</ins>, firstName __NN__, lastName __NN__, username __UK__ __NN__, password __NN__, email __UK__ __NN__, photo, description, contact)                     |
| R02                | authenticated_user(<ins>id</ins>, firstName __NN__, lastName __NN__, username __UK__ __NN__, password __NN__, email __UK__ __NN__, photo, description, contact, balance __NN__ __CK__ balance>0)
| R03                | report(<ins>id</ins>,reporttext __NN__, reportdate __NN__, reportstateID -> report_stateNN, reportedid -> authenticated_user, reporterid -> authenticated_user)
| R04                | auction(<ins>id</ins>, name __NN__, startDate __NN__, startPrice __CK__ startPrice>=0 __NN__, currentPrice, lastBidDate,minBidDif __CK__ minBid>=0,photo,description, __CK__ currentPrice>= startPrice,__CK__ lastBidDate>= startDate,ownerID ->authenticated_user __NN__,categoryID -> category ,ManufactorId->manufactor ,endDate,winnerId->authenticated_user, __CK__ endDate>=startDate)
| R05                | review (<ins>id</ins>, reviewerID -> authenticated_userNN, reviewedID -> authenticated_user __NN__, reviewdate __NN__ DF Today, comment,rating __NN__ __CK__ 0<=rating<=5 ) 
| R06                | category(<ins>id</ins>, name __UK__ __NN__) |
| R07                | manufactor (<ins>id</ins>,name __UK__ __NN__ ) | 
| R08                | bid (<ins>id</ins>,userID -> authenticated_user __NN__, auctionID-> auction __NN__, value __NN__ __CK__ value>=0, biddate __NN__ DF Today) |
| R09                | follow(<ins>auctionId</ins> -> auction , <ins>user</ins> ->authenticated_user) |
| R10                | report_state(<ins>id</ins>,state __UK__ __NN__)
| R11                | message(<ins>id</ins>,authenticatedUserId -> authenticated_user __NN__, auctionId -> auction __NN__, text __NN__, date __NN__)
| R12                | notification(<ins>id</ins>,date __NN__,beenRead __DF__ False)
| R13                | bid_notification(<ins>notificationId</ins>->notification ,bidId->bid )
| R14                | auction_ending_notification(<ins>notificationId</ins>->notification, auctionId->auction)
| R15                | auction_ended_notification(<ins>notificationId</ins>->notification,auctionId->auction)
| R16                | auction_canceled_notification(<ins>notificationId</ins>->notification,auctionId->auction)

We used E/R for the Notifications (since there is a large number of subclasses), object-oriented for Users (since the generalization is disjoint) and use Nulls for Auctions (since there is only one subclass which has few attributes)

### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| Now| DATE DEFAULT CURRENT_TIME_STAMP      

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

| **TABLE R01**   | admin               |
| --------------  | ---                |
| **Keys**        | { id }, {username}, { email }  |
| **Functional Dependencies:** |       |
| FD0101          | id → {firstName, lastName, username, password, email, photo, description, contact } |
| FD0102          | username → {id,firstName, lastName, password, email, photo, description, contact } |
| FD0103          | email → {id, firstName, lastName,username, password, photo, description, contact} |
| **NORMAL FORM** | BCNF               |

| **TABLE R02**   | authenticated_user  |
| --------------  | ---                |
| **Keys**        | { id }, {username}, { email }  |
| **Functional Dependencies:** |       |
| FD0101          | id → {firstName, lastName, username, password, email, photo, description, contact, balance } |
| FD0102          | username → {id,firstName, lastName, password, email, photo, description, contact, balance } |
| FD0103          | email → {id, firstName, lastName,username, password, photo, description, contact, balance } |
| **NORMAL FORM** | BCNF               |

| **TABLE R03**   | report  |
| --------------  | ---                |
| **Keys**        | { id }  |
| **Functional Dependencies:** |       |
| FD0101          |       id →  {reporttext NN, reportdate NN, reportStateID, reportedid, reporterid}          |
| **NORMAL FORM** | BCNF               |

| **TABLE R04**   | auction  |
| --------------  | ---                |
| **Keys**        | { id }  |
| **Functional Dependencies:** |       |
| FD0101          |       id →  {name, startDate, startPrice, currentPrice, lastBidDate, minBidDif, photo, description,ownerID,categoryID, ManufactorId, endDate,winnerId}          |
| **NORMAL FORM** | BCNF               |

| **TABLE R05**   | review  |
| --------------  | ---                |
| **Keys**        | { id }  |
| **Functional Dependencies:** |       |
| FD0101          |       id → {reviewerID, reviewedID, reviewdate, comment, rating}|
| **NORMAL FORM** | BCNF               |

| **TABLE R06**   | category  |
| --------------  | ---                |
| **Keys**        | { id } , {name} |
| **Functional Dependencies:** |       |
| FD0101          |       id → {name}  |
| FD0102          |       name → {o}  |
| **NORMAL FORM** | BCNF               |

| **TABLE R07**   | manufactor               |
| --------------  | ---                |
| **Keys**        | { id }, { name }   |
| **Functional Dependencies:**|        |
| FD0701          | id → {name}        |
| FD0702          | name → {id} |
| **NORMAL FORM** | BCNF               |


| **TABLE R08**   | bid               |
| --------------  | ---                |
| **Keys**        | { id }             |
| **Functional Dependencies:**|        |
| FD0901          | id → {userID, auctionID, value, biddate}  |
| **NORMAL FORM** | BCNF               |

| **TABLE R09**   | follow               |
| --------------  | ---                |
| **Keys**        | {userId,auctionId}|
| **Functional Dependencies:**|        |
| FD1001          | {userId,auctionId} → {userId, auctionId}  |
| **NORMAL FORM** | BCNF               |

| **TABLE R10**   | report_state               |
| --------------  | ---                |
| **Keys**        | { id}, {state}    |
| **Functional Dependencies:**|        |
| FD1101          | id → {state}      |
| FD1102          | state → {id}      |
| **NORMAL FORM** | BCNF               |

| **TABLE R11**   | message          |
| --------------  | ---                |
| **Keys**        | { id}            |
| **Functional Dependencies:**|        |
| FD1201          | id → {authenticatedUserId, auctionId, text, date}      |
| **NORMAL FORM** | BCNF               |


| **TABLE R12**   | notification|
| --------------  | ---                |
| **Keys**        | {id}            |
| **Functional Dependencies:**|        |
| FD1301          | id → {data,beenRead}      |
| **NORMAL FORM** | BCNF               |


| **TABLE R13**   | bid_notification               |
| --------------  | ---                |
| **Keys**        | { notificationId}              |
| **Functional Dependencies:**|        |
| FD01401          | notificationId → {bidId}  |
| **NORMAL FORM** | BCNF               |

| **TABLE R14**   | auction_ending_notification |
| --------------  | ---                |
| **Keys**        | { notificationId}              |
| **Functional Dependencies:**|        |
| FD01501          | notificationId → {auctionId}  |
| **NORMAL FORM** | BCNF               |

| **TABLE R15**   | auction_ended_notification |
| --------------  | ---                |
| **Keys**        | { notificationId}              |
| **Functional Dependencies:**|        |
| FD01601          | notificationId → {auctionId}  |
| **NORMAL FORM** | BCNF               |

| **TABLE R16**   | auction_canceled_notification |
| --------------  | ---                |
| **Keys**        | { notificationId}              |
| **Functional Dependencies:**|        |
| FD01701          | notificationId → {auctionId}  |
| **NORMAL FORM** | BCNF               |


---


## A6: Indexes, triggers, transactions and database population

> Includes the triggers, indexes and transactions, so we prevent undesirable effects in the database and we can also improve some efficiency using indexes.

### 1. Database Workload
 
> A study of the predicted system load (database load).
> Estimate of tuples at each relation.

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| R01                | admin                         | 10    | 1/year
| R02                | authenticated_user             | 10k   | 100/day
| R03                | report                        | 1k    | 10/day
| R04                | auction                       | 10k   | 100/day
| R05                | review                        | 1k    | 10/day  
| R06                | category                      | 10    | 1/year  
| R07                | manufactor                    | 10    | 1/year
| R08                | bid                           | 100k  | 1K/day
| R09                | follow                        | 100k  | 1K/day
| R10                | report_state                   | 1     | ~0
| R11                | message                       | 1M    | 10k/day
| R12                | notification                  | 1M    | 10k/day
| R13                | bid_notification               | 1M    | 10k/day 
| R14                | auction_ending_notification     | 100k  | 1k/day
| R15                | auction_ended_notification      | 100k  | 1k/day
| R16                | auction_canceled_notification   | 100k  | 1k/day

### 2. Proposed Indices

#### 2.1. Performance Indices
 
> Indices proposed to improve performance of the identified queries.

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | auction    |
| **Attribute**       | currentprice   |
| **Type**            | B-tree             |
| **Cardinality**     | Attribute cardinality:  high |
| **Clustering**      | No             |
| **Justification**   | Table 'auction' is large. It is frequently accessed to obtain auctions. Filtering is done by price range and auctions can be ordered by price. A b-tree index allows for faster date range queries based on the price and faster sorting. However, expected update frequency is high, so no clustering is proposed.|
| `SQL code`  |CREATE INDEX auction_price ON Auction USING btree (currentprice);|

| **Index**           | IDX02                                  |
| ---                 | ---                                    |
| **Relation**        | auction    |
| **Attribute**       | idcategory   |
| **Type**            | hash             |
| **Cardinality**     | Attribute cardinality: low  |
| **Clustering**      | No             |
| **Justification**   | Table 'auction' is frequently accessed to obtain a auctions. Filtering is done by exact match, thus an hash type is best suited. From the different candidate indexes on the table 'auction', categoryid is the most interesting since obtaining all auctions for a given category is a frequent request. However, expected update frequency is high and cardinality is low, so clustering is not proposed.|
| `SQL code`  |CREATE INDEX auction_category ON Auction USING hash(idcategory);  |

| **Index**           | IDX03                                  |
| ---                 | ---                                    |
| **Relation**        | bid    |
| **Attribute**       | auctionid   |
| **Type**            | hash            |
| **Cardinality**     | Attribute cardinality: high |
| **Clustering**      | No             |
| **Justification**   | Table 'bid' is frequently accessed to obtain bids from a certain auction. Filtering is done by exact match, thus an hash type is best suited. Cardinality is high (the number of auctions), but update frequency is also very high, so clustering is not proposed.|
| `SQL code`  | CREATE INDEX bid_auction ON bid USING hash (auctionid);|


#### 2.2. Full-text Search Indices 

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.  

| **Index**           | IDX11                                  |
| ---                 | ---                                    |
| **Relation**        | auction    |
| **Attribute**       | name, description  |
| **Type**            | GiST              |
| **Clustering**      | No                |
| **Justification**   | To enable full-text search features to look for auctions based on matching names or descriptions. The index type is GiST because the indexed fields are expected to change often.   |

`SQL code` 
```sql
ALTER TABLE auction
ADD COLUMN tsvectors TSVECTOR;

CREATE FUNCTION auction_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.name), 'A') ||
         setweight(to_tsvector('english', NEW.description), 'B')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.name <> OLD.name OR NEW.description <> OLD.description) THEN
           NEW.tsvectors = (
             setweight(to_tsvector('english', NEW.name), 'A') ||
             setweight(to_tsvector('english', NEW.description), 'B')
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER auction_search_update
 BEFORE INSERT OR UPDATE ON auction
 FOR EACH ROW
 EXECUTE PROCEDURE auction_search_update();

CREATE INDEX auction_search_idx ON auction USING GIST (tsvectors);

```
| **Index**           | IDX12                                  |
| ---                 | ---                                    |
| **Relation**        | authenticated_user |
| **Attribute**       | username, firstName, lastName, description, email  |
| **Type**            | GiST              |
| **Clustering**      | No                |
| **Justification**   | To enable full-text search features to look for users based on matching username, firstName, lastName, description or email. The index type is GiST because the indexed fields are expected to change often.

`SQL code` 
```sql
ALTER TABLE user
ADD COLUMN tsvectors TSVECTOR;
CREATE FUNCTION user_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.username), 'A') ||
         setweight(to_tsvector('english', NEW.firstName), 'B') ||
         setweight(to_tsvector('english', NEW.lastName), 'B') ||
         setweight(to_tsvector('english', NEW.email), 'C') ||
         setweight(to_tsvector('english', NEW.contact), 'C') 
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.username <> OLD.username OR NEW.firstName <> OLD.firstName OR NEW.lastName <> OLD.lastName OR NEW.description <> OLD.description OR NEW.email <> OLD.email) THEN
           NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.username), 'A') ||
         setweight(to_tsvector('english', NEW.firstName), 'B') ||
         setweight(to_tsvector('english', NEW.lastName), 'B') ||
         setweight(to_tsvector('english', NEW.email), 'C') ||
         setweight(to_tsvector('english', NEW.contact), 'C') 
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER user_search_update
 BEFORE INSERT OR UPDATE ON user
 FOR EACH ROW
 EXECUTE PROCEDURE user_search_update();

CREATE INDEX user_search_idx ON user USING GIST (tsvectors);
```


### 3. Triggers
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  

| **Trigger**      | TRIGGER01                              |
| ---              | ---                                    |
| **Description**  | The owner of an auction cannot bid in its own auction. |
| `SQL code`       |

```sql
CREATE OR REPLACE FUNCTION owner_auction()
 RETURNS trigger
 LANGUAGE plpgsql
AS $function$
	BEGIN
        IF EXISTS (SELECT * FROM auction as A WHERE NEW.userid = a.ownerid and a.id = new.auctionid) THEN
           RAISE EXCEPTION 'The owner of an auction cannot bid in its own auction';
        END IF;
        RETURN NEW;
	END;
$function$
;

create trigger owner_auction before
insert or update on bid for each row execute procedure owner_auction();
```


| **Trigger**      | TRIGGER02                              |
| ---              | ---                                    |
| **Description**  | The added bid must be at least 'minBidDiff' greater than the previous one and its date must be later than the previous bid of that auction. |
| `SQL code`                                             || 

```sql

CREATE OR REPLACE FUNCTION min_bid_diff()
 RETURNS trigger
 LANGUAGE plpgsql
AS $function$
DECLARE mindiff float8;
		last_price float8;
		startprice float8;

begin
		
		select auction.startprice, auction.currentprice, auction.minbiddif  from auction where NEW.auctionID = auction.id into startprice, last_price, mindiff;
		
			
		if  startprice > NEW.value THEN
           RAISE EXCEPTION 'The bid value must be greater than %.', startprice;
        elsif last_price is not null and  last_price + mindiff > NEW.value THEN
           RAISE EXCEPTION 'The bid value must be greater than % ', last_price+mindiff;
        END IF;
        RETURN NEW;
END
$function$
;

create trigger min_bid_diff before
insert or update on
    bid for each row execute procedure min_bid_diff();
```


| **Trigger**      | TRIGGER03                            |
| ---              | ---                                    |
| **Description**  | One authenticated user cannot report another authenticaded user more than once  |
| `SQL code`       
```sql
CREATE OR REPLACE FUNCTION one_report()
 RETURNS trigger
 LANGUAGE plpgsql
AS $function$
	BEGIN
	IF EXISTS (SELECT * FROM Report as R WHERE NEW.reporterid = R.reporterid and R.reportedid = new.reportedid) THEN
           RAISE EXCEPTION 'Cant report a user more than once';
        END IF;
        RETURN NEW;
	END;
$function$
;

create trigger one_report before
insert or update on
    report for each row execute procedure one_report();
```

| **Trigger**      | TRIGGER04                           |
| ---              | ---                                    |
| **Description**  | The user must have a superior balance than the amount they are trying to bid  |
| `SQL code` 
```sql
CREATE OR REPLACE FUNCTION must_have_balance()
 RETURNS trigger
 LANGUAGE plpgsql
AS $function$
	BEGIN
		if EXISTS (select * from authenticated_user where new.userid = id and new.value > balance) then 
		raise exception 'Insuficient balance to bid that value';
		end if;
		return new;
	END;
$function$
;

create trigger check_balance before
insert or update on
    bid for each row execute procedure must_have_balance();
```

| **Trigger**      | TRIGGER05                          |
| ---              | ---                                    |
| **Description**  | The user cannot bid on an auction already won.  |
| `SQL code` 

```sql
CREATE OR REPLACE FUNCTION bid_already_won()
 RETURNS trigger
 LANGUAGE plpgsql
AS $function$
	BEGIN
		if EXISTS (select * from auction where new.auctionid = id and winnerid is not null) then 
		raise exception 'Cannot bid on an auction already won';
		end if;
		return new;
	END;
$function$
;

create trigger already_won before
insert or update on
    bid for each row execute procedure bid_already_won();
```

| **Trigger**      | TRIGGER06                          |
| ---              | ---                                    |
| **Description**  | When a bid is added to an auction, the balance of the the person who was winning is retrieved to them and the balance of the person who made the bid is reduced  |
| `SQL code` 
```sql
CREATE OR REPLACE FUNCTION update_balance()
 RETURNS trigger
 LANGUAGE plpgsql
AS $function$
DECLARE 
		last_price float8;
		last_bidder int4;

begin
		
		select userid , value  from bid  where NEW.auctionID = bid.auctionID and new.id != bid.id order by value desc
				into last_bidder, last_price;
			
		if last_bidder is not null then
			update authenticated_user set balance = (balance+last_price) where id=last_bidder;
			
		end if;
		update authenticated_user set balance = (balance-new.value) where id=new.userid;
        RETURN NEW;
END
$function$
;

create trigger update_balance after
insert or update on
    bid for each row execute procedure update_balance();
```

| **Trigger**      | TRIGGER07                          |
| ---              | ---                                    |
| **Description**  | When a new bid is added, the current price and last bid date of the auction needs to be updated  |
| `SQL code` 
```sql
CREATE OR REPLACE FUNCTION update_current_price()
 RETURNS trigger
 LANGUAGE plpgsql
AS $function$
	BEGIN
		update auction set currentprice = new.value, lastbiddate =new.biddate where auction.id = new.auctionid;
		return new;
	END;
$function$
;

create trigger update_current_price after
insert or update on
    bid for each row execute procedure update_current_price();
```

| **Trigger**      | TRIGGER08                       |
| ---              | ---                                    |
| **Description**  |  When an update occurs in the auction relation we check if the auction has a winner, if thats true we update the owner balance. |
| `SQL code` 
```sql
CREATE OR REPLACE FUNCTION update_owner_balance()
 RETURNS trigger
 LANGUAGE plpgsql
AS $function$
declare  
	winner int4;
	winvalue float8;
	last_bidder int4;
begin
	
		if (NEW.winnerid IS NULL OR NEW.winnerid=OLD.winnerid) then
			return new;
		end if;
		
		select winnerid, currentprice from auction  where auction.id = new.id into winner, winvalue;
		
		if winvalue is null then
			raise exception 'Current Price is null';
		elsif winner is not null then
			raise exception 'Auction already has a winner';
		else
			select bid.userid  from bid where bid.auctionid = new.id and bid.value = winvalue into last_bidder;
			if last_bidder is not null then
				update authenticated_user  set balance  = (balance+ winvalue)
						where id=new.ownerid;
			else
				raise exception 'Auction already has a winner';
			end if;	
		end if;
	
	
        RETURN NEW;
END
$function$
;

create trigger update_owner_balance before
update on auction for each row execute procedure update_owner_balance();
```

| **Trigger**      | TRIGGER09                       |
| ---              | ---                                    |
| **Description**  |  An auction can only be deleted when no one bidded on it. |
| `SQL code` 
```sql

CREATE OR REPLACE FUNCTION delete_auction()
 RETURNS trigger
 LANGUAGE plpgsql
AS $function$
	BEGIN
	if exists(select * from bid where auctionid = old.id) then 
			RAISE EXCEPTION 'Cannot erase an auction that people have bidded on';
		end if;
		return old;
	END;
$function$
;


create trigger cancel_auction before
delete on
    auction for each row execute procedure delete_auction();
```


| **Trigger**      | TRIGGER10                       |
| ---              | ---                                    |
| **Description**  |  Cannot bid on an auction that you are the last person to bid. |
| `SQL code` 
```sql
CREATE OR REPLACE FUNCTION same_bidder()
 RETURNS trigger
 LANGUAGE plpgsql
AS $function$
	BEGIN
		if (select userid  from bid where new.auctionid = auctionid order by value desc limit 1) = new.userid then 
		raise exception 'Cannot bid on an auction that you are the last person to bid';
		end if;
		return new;
	END;
$function$
;

    
create trigger same_bidder before
insert or update on
    bid for each row execute procedure same_bidder();
```

---

### 4. Transactions
 
> Transactions needed to assure the integrity of the data.  

| SQL Reference   | TRAN01|
| --------------- | ----------------------------------- |
| Description     | Get number of active auctions as well as up to 10 active auctions
| Justification   | In the middle of the transaction, the insertion of new rows in the auction table can occur, which implies that the information retrieved in both selects is different, consequently resulting in a Phantom Read. According to SQL standard, the isolation level would need to be serializable. However, postgreSQL's repeatable read isolation level doesn't allow phantom reads to occur. It's READ ONLY because it only uses Selects.  |
| Isolation level | REPEATABLE READ READ ONLY |
```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY;

-- Get number of active auctions
SELECT COUNT(*)
FROM auction
WHERE CURRENT_TIMESTAMP < enddate;

-- Get active auctions (limit 10)
SELECT (enddate-CURRENT_TIMESTAMP    ) AS timeleft,auction.name AS productName,auction.currentprice + auction.minbiddif AS minBid,
                                                photo,category.name AS category
FROM auction INNER JOIN category ON auction.categoryid = category.id
WHERE CURRENT_TIMESTAMP < enddate
LIMIT 10;

END TRANSACTION;
```

| SQL Reference   | TRAN02|
| --------------- | ----------------------------------- |
| Description     | full-text search auctions and retrieve the number of results and up to 10 auctions
| Justification   | In the middle of the transaction, the insertion or update of rows in the auction table can occur, which implies that the information retrieved in both selects is different, consequently resulting in a Phantom Read. According to SQL standard, the isolation level would need to be serializable. However, postgreSQL's repeatable read isolation level doesn't allow phantom reads to occur. It's READ ONLY because it only uses Selects. |
| Isolation level | REPEATABLE READ READ ONLY |
```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY;

SELECT COUNT(*)
FROM auction
WHERE tsvectors @@ plainto_tsquery('english', $query);


 
SELECT CASE 
    WHEN CURRENT_TIMESTAMP < enddate
        THEN enddate-CURRENT_TIMESTAMP
        ELSE (0 * interval '1 minute')
        END
    AS timeleft,
    auction.name AS productName,auction.currentprice + auction.minbiddif AS minBid,photo,category.name AS category
FROM auction INNER JOIN category ON auction.categoryid = category.id
WHERE tsvectors @@ plainto_tsquery('english', $query)
ORDER BY ts_rank(tsvectors, plainto_tsquery('english', $query)) DESC
LIMIT 10;


END TRANSACTION;
```
| SQL Reference   | TRAN03 |
| --------------- | ----------------------------------- |
| Description     | full-text search users and retrieve the number of results and up to 10 users
| Justification   | In the middle of the transaction, the insertion or update of rows in the authenticateduser table can occur, which implies that the information retrieved in both selects is different, consequently resulting in a Phantom Read. According to SQL standard, the isolation level would need to be serializable. However, postgreSQL's repeatable read isolation level doesn't allow phantom reads to occur. It's READ ONLY because it only uses Selects. |
| Isolation level | REPEATABLE READ READ ONLY |
```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY;

SELECT COUNT(*)
FROM authenticateduser
WHERE tsvectors @@ plainto_tsquery('english', $query);


 
SELECT username,firstname ,lastname ,photo 
FROM authenticateduser
WHERE tsvectors @@ plainto_tsquery('english', $query)
ORDER BY ts_rank(tsvectors, plainto_tsquery('english', $query)) DESC
LIMIT 10;


END TRANSACTION;
```
| SQL Reference   | TRAN04 |
| --------------- | ----------------------------------- |
| Description     | Creating new bid
| Justification   | If a user makes 2 bids at the same time and the balance read in the second transaction is read before the balance of the first transaction is updated, the final balance will be the resulting balance of the transaction that finishes last. This leads to a serialization anomaly.|
| Isolation level | SERIALIZABLE |
```sql
begin transaction;

set transaction isolation level serializable;

insert  into bid (id,userid, auctionid, value) values ($id,$userid, $auctionid, $bid_value);

end transaction;
```


## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
> 
> The database creation script and the population script should be presented as separate elements.
> The creation script includes the code necessary to build (and rebuild) the database.
> The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

```sql
-- ----------------------------------------------------------
-- CREATE TABLES
-- ----------------------------------------------------------

Drop table if exists "admin" cascade;

CREATE TABLE "admin" (
	id serial4 NOT NULL,
	firstname varchar(20) NOT NULL,
	lastname varchar(20) NOT NULL,
	username varchar(25) NOT NULL,
	"password" varchar(100) NOT NULL,
	email varchar(30) NOT NULL,
	photo varchar(100) NULL,
	description varchar(200) NULL,
	contact varchar(15) NULL,
	CONSTRAINT admin_email_key UNIQUE (email),
	CONSTRAINT admin_pkey PRIMARY KEY (id),
	CONSTRAINT admin_username_key UNIQUE (username)
);


Drop TABLE if exists authenticated_user cascade;

CREATE TABLE authenticated_user (
	id serial4 NOT NULL,
	firstname varchar(20) NULL,
	lastname varchar(20) NULL,
	username varchar(25) NULL,
	"password" varchar(100) NULL,
	email varchar(30) NULL,
	photo varchar(100) NULL,
	description varchar(200) NULL,
	contact varchar(15) NULL,
	balance int NULL,
	tsvectors tsvector NULL,
	CONSTRAINT authenticateduser_balance_check CHECK ((balance >= 0)),
	CONSTRAINT authenticateduser_pkey PRIMARY KEY (id)
);
CREATE INDEX user_search_idx ON authenticated_user USING gist (tsvectors);

Drop TABLE if exists category cascade;

CREATE TABLE category (
	id serial4 NOT NULL,
	"name" varchar(50) NOT NULL,
	CONSTRAINT category_name_key UNIQUE (name),
	CONSTRAINT category_pkey PRIMARY KEY (id)
);


Drop TABLE if exists manufactor cascade;

CREATE TABLE manufactor (
	id serial4 NOT NULL,
	"name" varchar(50) NOT NULL,
	CONSTRAINT manufactor_name_key UNIQUE (name),
	CONSTRAINT manufactor_pkey PRIMARY KEY (id)
);



Drop TABLE if exists notification cascade;

CREATE TABLE notification (
	id serial4 NOT NULL,
	"date" date NOT NULL,
	beenread bool NULL DEFAULT false,
	CONSTRAINT notification_pkey PRIMARY KEY (id)
);


Drop TABLE if exists report_state cascade;

CREATE TABLE report_state (
	id serial4 NOT NULL,
	state varchar(50) NOT NULL,
	CONSTRAINT reportstate_pkey PRIMARY KEY (id),
	CONSTRAINT reportstate_state_key UNIQUE (state)
);


Drop TABLE if exists auction cascade;

CREATE TABLE auction (
	id serial4 NOT NULL,
	"name" varchar(50) NOT NULL,
	startdate timestamp NOT NULL,
	startprice float8 NOT NULL,
	currentprice float8 NULL,
	lastbiddate timestamp NULL,
	minbiddif float8 NULL,
	photo varchar(100) NULL,
	description text NULL,
	ownerid int4 NOT NULL,
	categoryid int4 NOT NULL,
	manufactorid int4 NOT NULL,
	enddate timestamp NOT NULL,
	winnerid int4 NULL,
	tsvectors tsvector NULL,
	CONSTRAINT auction_check CHECK ((currentprice >= startprice)),
	CONSTRAINT auction_check1 CHECK ((lastbiddate >= startdate)),
	CONSTRAINT auction_check2 CHECK ((enddate >= startdate)),
	CONSTRAINT auction_minbiddif_check CHECK ((minbiddif >= (0)::double precision)),
	CONSTRAINT auction_pkey PRIMARY KEY (id),
	CONSTRAINT auction_startprice_check CHECK ((startprice >= (0)::double precision)),
	CONSTRAINT auction_categoryid_fkey FOREIGN KEY (categoryid) REFERENCES category(id),
	CONSTRAINT auction_manufactorid_fkey FOREIGN KEY (manufactorid) REFERENCES manufactor(id),
	CONSTRAINT auction_ownerid_fkey FOREIGN KEY (ownerid) REFERENCES authenticated_user(id),
	CONSTRAINT auction_winnerid_fkey FOREIGN KEY (winnerid) REFERENCES authenticated_user(id)
);
CREATE INDEX auction_price ON auction USING btree (currentprice);
CREATE INDEX auction_search_idx ON auction USING gist (tsvectors);


Drop TABLE if exists auction_canceled_notification cascade;

CREATE TABLE auction_canceled_notification (
	notificationid int4 NOT NULL,
	auctionid int4 NOT NULL,
	CONSTRAINT auctioncancelednotification_pkey PRIMARY KEY (notificationid),
	CONSTRAINT auctioncancelednotification_auctionid_fkey FOREIGN KEY (auctionid) REFERENCES auction(id),
	CONSTRAINT auctioncancelednotification_notificationid_fkey FOREIGN KEY (notificationid) REFERENCES authenticated_user(id)
);

Drop TABLE if exists auction_ended_notification cascade;

CREATE TABLE auction_ended_notification (
	notificationid int4 NOT NULL,
	auctionid int4 NOT NULL,
	CONSTRAINT auctionendednotification_pkey PRIMARY KEY (notificationid),
	CONSTRAINT auctionendednotification_auctionid_fkey FOREIGN KEY (auctionid) REFERENCES auction(id),
	CONSTRAINT auctionendednotification_notificationid_fkey FOREIGN KEY (notificationid) REFERENCES authenticated_user(id)
);


Drop TABLE if exists auction_ending_notification cascade;

CREATE TABLE auction_ending_notification (
	notificationid int4 NOT NULL,
	auctionid int4 NOT NULL,
	CONSTRAINT auctionendingnotification_pkey PRIMARY KEY (notificationid),
	CONSTRAINT auctionendingnotification_auctionid_fkey FOREIGN KEY (auctionid) REFERENCES auction(id),
	CONSTRAINT auctionendingnotification_notificationid_fkey FOREIGN KEY (notificationid) REFERENCES authenticated_user(id)
);


Drop TABLE if exists bid cascade;

CREATE TABLE bid (
	id serial4 NOT NULL,
	userid int4 NOT NULL,
	auctionid int4 NOT NULL,
	value float8 NOT NULL,
	biddate timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
	CONSTRAINT bid_pkey PRIMARY KEY (id),
	CONSTRAINT bid_value_check CHECK ((value >= (0)::double precision)),
	CONSTRAINT bid_auctionid_fkey FOREIGN KEY (auctionid) REFERENCES auction(id),
	CONSTRAINT bid_userid_fkey FOREIGN KEY (userid) REFERENCES authenticated_user(id)
);


Drop TABLE if exists bid_notification cascade;

CREATE TABLE bid_notification (
	notificationid int4 NOT NULL,
	bidid int4 NOT NULL,
	CONSTRAINT bidnotification_pkey PRIMARY KEY (notificationid),
	CONSTRAINT bidnotification_bidid_fkey FOREIGN KEY (bidid) REFERENCES bid(id),
	CONSTRAINT bidnotification_notificationid_fkey FOREIGN KEY (notificationid) REFERENCES notification(id)
);


Drop TABLE if exists follow cascade;

CREATE TABLE follow (
	userid int4 NOT NULL,
	auctionid int4 NOT NULL,
	CONSTRAINT follow_pkey PRIMARY KEY (userid, auctionid),
	CONSTRAINT follow_auctionid_fkey FOREIGN KEY (auctionid) REFERENCES auction(id),
	CONSTRAINT follow_userid_fkey FOREIGN KEY (userid) REFERENCES authenticated_user(id)
);

Drop TABLE if exists message cascade;

CREATE TABLE message (
	id serial4 NOT NULL,
	authenticateduserid int4 NOT NULL,
	auctionid int4 NOT NULL,
	"text" text NULL,
	"date" timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
	CONSTRAINT message_pkey PRIMARY KEY (id),
	CONSTRAINT message_auctionid_fkey FOREIGN KEY (auctionid) REFERENCES auction(id),
	CONSTRAINT message_authenticateduserid_fkey FOREIGN KEY (authenticateduserid) REFERENCES authenticated_user(id)
);


Drop TABLE if exists report cascade;

CREATE TABLE report (
	id serial4 NOT NULL,
	reporttext varchar(500) NOT NULL,
	reportdate date NOT NULL,
	reportstateid int4 NOT NULL,
	reportedid int4 NOT NULL,
	reporterid int4 NOT NULL,
	CONSTRAINT report_pkey PRIMARY KEY (id),
	CONSTRAINT report_reportedid_fkey FOREIGN KEY (reportedid) REFERENCES authenticated_user(id),
	CONSTRAINT report_reporterid_fkey FOREIGN KEY (reporterid) REFERENCES authenticated_user(id),
	CONSTRAINT report_reportstateid_fkey FOREIGN KEY (reportstateid) REFERENCES report_state(id)
);


Drop TABLE if exists review cascade;

CREATE TABLE review (
	id serial4 NOT NULL,
	reviewerid int4 NOT NULL,
	reviewedid int4 NOT NULL,
	reviewdate date NOT NULL DEFAULT CURRENT_DATE,
	"comment" varchar(250) NULL,
	rating int4 NOT NULL,
	CONSTRAINT review_pkey PRIMARY KEY (id),
	CONSTRAINT review_rating_check CHECK (((0 < rating) AND (rating <= 5))),
	CONSTRAINT review_reviewedid_fkey FOREIGN KEY (reviewedid) REFERENCES authenticated_user(id),
	CONSTRAINT review_reviewerid_fkey FOREIGN KEY (reviewerid) REFERENCES authenticated_user(id)
);


```

### A.2. Database population

> Only a sample of the database population script may be included here, e.g. the first 10 lines. The full script must be available in the repository.

```sql
--user
insert into authenticated_user  (id, firstname, lastname, username,password, email,photo, description, contact,balance ) values (1, 'Crissy', 'Petley', 'cpetley0','qwerty' ,'cpetley0@wordpress.org',' ' ,'Música é vida', '929507690',234.0);
insert into authenticated_user  (id, firstname, lastname, username,password, email,photo, description, contact,balance) values (2, 'Reece', 'Bainton', 'rbainton1','1234321' ,'rbainton1@unc.edu', ' ','melhor clarinetista português', '919119298',23423.0);
insert into authenticated_user  (id, firstname, lastname, username,password, email,photo, description, contact,balance) values (3, 'Benedetta', 'Driutti', 'bdriutti2','lmaook1234' ,'bdriutti2@last.fm', ' ','vive a vida', '916135290', 1312.0);
insert into authenticated_user  (id, firstname, lastname, username,password, email,photo, description, contact,balance) values (4, 'Leontine', 'Matteoli', 'lmatteoli3', 'xdlollmaokekw','lmatteoli3@wordpress.org',' ' ,'Tenho 100 instrumentos na minha garagem', '963413227', 21342.0);
insert into authenticated_user  (id, firstname, lastname, username,password, email,photo, description, contact,balance) values (5, 'Eugenie', 'Saint', 'esaint4', 'gigachad493','esaint4@sphinn.com',' ' ,'Life is a wild ride', '921412112', 423423.0);

--report_state 
insert into report_state (id, state) values (1, 'open');
insert into report_state (id, state) values (2, 'closed');

--report
insert into report (id, reporttext, reportdate, reportedid, reporterid, reportstateid) values (1, 'O instrumento veio com defeitos', '2022-10-26 12:00:00.083', 2, 3, 1);
insert into report (id, reporttext, reportdate, reportedid, reporterid, reportstateid) values (2, 'As caravelhas do violino vieram partidas', '2022-3-16 19:14:12.086', 4, 1, 1);
insert into report (id, reporttext, reportdate, reportedid, reporterid, reportstateid) values (3, 'Unspecified injury of prostate', '2022-2-25 14:12:45.982', 4, 3, 1);
```

---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUP2211, 30/10/2022
 
* Afonso Baldo, up202004598@edu.fe.up.pt 
* João Reis, up202007227@edu.fe.up.pt
* Pedro Gomes, up202006322@edu.fe.up.pt
* Rui Pires (editor), up202008252@edu.fe.up.pt