# ER: Requirements Specification Component

> The future of online auctions. From music lovers to musicians. Bid and Auction your favorite musical instruments.

## A1: MelodyAuctions
>This artifact introduces the context and motivation of the project, and briefly describes the web information system.
<br>

> MelodyAuctions is being developed by a small group of FEUP students, as a product targeted at individuals who desire to purchase or auction musical instruments, those are the stakeholders of our product, and we seek to satisfy most of their needs.\
> The project's main goal is the development of a web-based auctioning system focused on musical instruments and/or their accessories. This is a way for musicians and music enthusiasts to auction and bid in their dream instruments' auction, who may hold a lot of financial value. There will be a team of administrators, which will ensure the management of the system.\
> The system allows its authenticated users to auction their musical instruments and it also allows an authenticated user to bid in any auction. Users will also be allowed to search any musical instrument either by their name, category, the name of its manufacturer, its auction date, and its auction starting bid price. Notifications will be apart of the system anytime users need to be notified on different occasions.\
> Users will have different permissions. Those include administrators, which will possess complete access and modification features, they may delete an auction, and ban users. Registered users, either by Google or by manual registering themselves, who have the privileges mentioned below (create auctions and bid in an auction), they will be able to modify their profiles with their basic information and their profile picture, and they also will be able to rate the auctioneers either by creating a review, with a score assigned to it. In order for the users to be able to bid they'll have to deposit balance to their account using Paypal. Last but not least, there will also be non authenticated users that will be able to see on going auctions and also search for them.\
> One of our goals is to provide a platform with an adaptive design, providing an easy navigation to anyone who's interested in musical instruments.
---

## A2: Actors and User stories
>This artifact contains the specification of the actors and their user stories. It is an agile documentation of the project requirements.
<br>

### 1. Actors

![Actors](uploads/cb146e2c7c14dc290b56957c855858cf/Actors.png)

> Figure 1: MelodyAuctions actors

| **Identifier** | **Description** |
|----------------|-----------------|
| User | Generic user that can access public data such as profiles, active and closed auctions |
| Visitor | Non-authenticated user that can sign-up or sign-in in the system |
| Authenticated User | Sign-in user that can create and follow an auction, check the user bidding history and his auctions, add credit to the account and bid on auctions |
| Bidder | Authenticated user that has a bid in an auction that can rate the seller or view the bidding history of the auction |
| Auction owner | Authenticated user that can edit auctions, manage the status of the auction and cancel the auction |
| Notifications | System responsible to alert user to new bids on the auctions that the user is participating or owns, the cancellation , winning, end or near ending of an auction that the user is participating or owns |
| Administrator | Authenticated user that is responsible for the moderation of the auctions and the management of users |
| OAuth API | External OAuth API that can be used to sign-up or sign-in to the system |
|PayPal REST API|External PayPal REST API that can be used to deposit credits in your acount through PayPal|


### 2. User Stories

### 2.0. Visitor
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US.001 | Sign-in | high | As a Visitor, I want to authenticate into the system, so that I can access privileged information |
| US.002 | Sign-up | high | As a Visitor, I want to register myself into the system, so that I can authenticate myself into the system |
| US.021 | OAuth API Sign-up | low | As a Visitor, I want to register a new account linked to my Google account, so that I do not need to create a whole new account to use the platform |
| US.022 | OAuth API Sign-in | low | As a Visitor, I want to sign-in through my Google account, so that I can authenticate myself into the system |


### 2.1. User
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US.101 | View Active Auctions | high | As a User, I want to view active auctions, so that I can see if there's any in which I want to participate or just for entertainment |
| US.102 | View User Profiles | high | As a User, I want to see view user profiles, so that I can see the trustability of others and see who's bidding in what |
| US.103 | Browse Auctions by Category | high | As a User, I want to browse auctions by category, so that I can only see the specific group of items that interest me |
| US.104 | Search Auctions | high | As a User, I want to search auctions, so that I look for only a very restrained group of items or even only a specific item. |
| US.105 | Search Users| high | As a User, I want to search other users' profiles, so that I can look into their info and contacts. |
| US.121 | Browse Auctions by price range | low | As a User, I want to search items by price range, so that I can see the cheapest (hence more attractive) items first |
| US.122 | Order by current bidding price | low | As a User, I want to order auctions by current bidding price, so that I can organize items to see the ones that interest me most first. |
| US.123 | Order by auction owner rating | low | As a User, I want to order auctions by auction owner rating, so that I can see the most trustable auctions first.
| US.124 | View the users with the most auctions.| low | As a User, I want to look at the users who have done the most auctions so that I can have a chance to interact with the most experienced users in the website.
| US.125 | View the most expensive auctions ever done| low | As a User, I want to view the most expensive auctions ever done so that I can satisfy my curiosity.

### 2.2. Authenticated User
|Identifier|Name|Priority|Description|
|--- | --- | --- | --- |
| US.201|  Create Auction  | high | As an Authenticated User, I want to create auctions, so that others can see the instrument I'm auctioning and  bid on it
| US.202|  Follow Auction | high | As an Authenticated User, I want to follow an auction, so that I can group my favorite auctions
| US.203| View Followed Auctions| high | As an Authenticated User, I want to view followed auctions, so that I can keep track of my favorite auctions
| US.204| View My Bidding History| high | As an Authenticated User, I want to view the auctions in which I have bid, so that I can reflect on my past bids and I don't have to remember them
| US.205|  View My Auctions | high | As an Authenticated User, I want to view my auctions, so that I can see who is biding on them or if they need to be updated
| US.206| Add Credit to Account| high | As an Authenticated User, I want to add credit to my account, so that I have funds to bid on auctions 
| US.207| Bid on Auction| high | As an Authenticated User, I want to bid on an auction, so that I can participate on auctions and buy items
| US.208| Log out |high| As an Authenticated User, I want to log out, so that my session ends and I can continue browsing anonymously
|US.209|Edit Profile|high| As an Authenticated User, I want to be able to edit information about my profile so that my profile is always up to date.
|US.2010| Delete my Profile|high|As an Authenticated  User, I want to be able to delete my profile so that my data is deleted website database.
|US.2011| View my Profile|high|As an Authenticated  User, I want to be able to view my profile so that I can see how others users see my profile.
| US.211| Report auction | medium | As an Authenticated User, I want to report an auction, so that I can notify administrators about suspicious auctions
| US.221| Use paypal as payment method| low | As an Authenticated  User, I want to be able to use paypal as a payment method, so that I don't have to give all my credit/debit card information
| US.222|  LiveChat  | low | As an Authenticated User, I want to be able to send and receive messages from other users interested in a certain auction so that I can interact with them.

### 2.3 Bidder
|Identifier|Name|Priority|Description|
|--- | --- | --- | --- |
| US.301|  View Auction Bidding History| high |As a Bidder, I want to view an auction bidding history so that I can keep track of the increase in the bidding values
| US.302|  Rate Seller | medium | As a Bidder, I want to rate a seller, so that other bidders can see my satisfaction/dissatisfaction.

### 2.4 Auction Owner
|Identifier|Name|Priority|Description|
|--- | --- | --- | --- |
| US.401|  Edit Auction | high | As an Auction Owner, I want to edit an auction, so that I can change its details.
| US.402|  Manage Auction Status| high |As an Auction Owner, I want to manage an Auction status so that I can open it earlier than what i previously planned 
| US.403|  Cancel Auction| high |As an Auction Owner, I want to cancel an auction so that I have a way of changing my mind if I desire.

### 2.5 Notifications
|Identifier|Name|Priority|Description|
|--- | --- | --- | --- |
| US.501|  New Bid on Owned or Participating Auction  | high | As a Notification, I want to notify a user when someone bids on their auctions or on an auction they have bid on before so that they can know if someone bid on those auctions without having to check it every time.
| US.502|  Owned or Participating Auction Ending| high |As a Notification , I want to notify a user when auctions they owned or participated in are ending so that they can make the last bid or have the reminder that my auction is ending.
| US.503| Owned or Participating Auction Ended| high | As a Notification, I want to notify users when auctions they owned or participated in end so that they can see who won the auction.
| US.504| Owned or Followed Auction Canceled| high | As a Notification, I want to notify users when auctions they owned or followed are canceled so that they can be informed preventively.
| US.505|  Owned or Participating Auction Winner | high | As a Notification, I want to notify a user about the winner of the auctions they owned or participated in so that they can deliver them the prize or know if they won the auction.


### 2.6 Adminstator
|Identifier|Name|Priority|Description|
|--- | --- | --- | --- |
| US.601|  Manage Auction  | high | As an Adminstator, I want to manage auctions , so that I can edit inappropriate information
| US.602|  Cancel Auction| high | As an Adminstator, I want to cancel auctions, so that I can remove fradulent auctions
|US.603|Administer User Accounts (search, view, edit, create)|high|As an Administator, I want to manage users, so I can edit inappropirate information|
| US.611| Manage Auction Reports| medium | As an Adminstator, I want to manage auction reports, so that I can see the most suspicious auctions
| US.612| Manage Categories| medium | As an Adminstator, I want to manage categories, so that I can keep the different categories relevant and up to date


### 3. Supplementary Requirements

#### 3.1. Business rules

|**Identifier**|**Name**|**Description**|
|---|---|---|
|BR101|Administrator Rule|Administrators cannot create or participate in auctions|
|BR102|Auction Cancelation|Auctions can only be canceled if there are no bids|
|BR103|User Bids|Users cannot bid if they have the current highest bid|
|BR104|Extended Auction|Auctions that have a bid in their last 15 minutes are extended another 30 minutes|
|BR105|User Credit|Users cannot bid if the amount exceeds the user balance|
|BR106|Auction owner bids|Auction owners cannot bid on their own auction|
|BR107|Bidder rates|Bidders can only rate sellers of auctions which they won|
|BR108|User Deletion|When users delete their account, all their personal information must be deleted but not other information relating to it (e.g., auctions which they won) |
|BR109|Auction date|The auction's start date must be before it's ending date|
|BR110|Bid date|A bid's date has to be after it's previous bid's date. All bids' dates must be between their corresponding auction's start and end date|
|BR111|Minimum bid increase|The difference between one bid and it's previous has to be at least a minimum ammount chosen by the corresponding auction's owner|

### 3.2.  Technical requirements
|Identifier|Name|Description|
|--- | --- | --- |
|TR01 |Availability|**The system must be available during 99% of the day. It's important that users know that they can access the system any time of the day.**
|TR02 |Accessibility|The system should make sure that any user is able to access it, regardless if they are handicap or not.
|TR03 |Usability|**The system should be simple and easy to use. MelodyAuctions is designed to be an easy navigation auctioning system that provides easy accessibility to all its users.**
|TR04 |Performance|  **The system must ensure short response times so it doesn't bore the users. It's important that operations run as smoothly as possible i.e When a user bids higher than the current bid, everyone must see it immediately.**
|TR05 |Web application|The system should be implemented as a web application with dynamic pages (HTML5, JavaScript, CSS3 and PHP).
|TR06 |Portability|  The back-end part of the system should work through different platforms (Linux, Mac etc.).
|TR07 |Database| The PostgreSQL  database management system must be used, with a version of 11 or higher.
|TR08 |Security| The system must possess an authentication system so that confidential information doesn't fall on the unauthenticated users hands.
|TR09 |Robustness| The system must expect and prepare for runtime errors, and handle them.
|TR10 |Scalability|The system must prepare itself for an exponential growth in the number of users.
|TR11 |Ethics|The system must respect the ethical principles in software development (for example, personal user details, or usage data, should not be collected nor shared without full acknowledgement and authorization from its owner)

### 3.3. Restrictions
|Identifier|Name|Description|
|--- | --- | --- |
|C01 |Deadline|  The system should be ready to be used at the beginning of January
|C02 |Development|  The system should be implemented using the languages and software proposed and provided by the professors of the curricular unity.
---

## A3: Information Architecture
>This artifact previews and empirically tests the user interface of the product to be developed. It also enables quick iterations on the design of the user interface.
<br>

### 1. Sitemap

![sitemap](uploads/e324054971564db02f79ac31df410f32/sitemap.png)
> Figure 2: Sitemap

### 2. Wireframes

#### UI01: Home Page
![Home](uploads/514e1a978858c94e620a9ba37a089cab/Home.png)
> **Figure 3: Home Wireframe** \
1- The admin page is only available to site administrators.\
2- This button shows a drop-down list with new notifications.\
3- Allows searching by Auctions and Users\
4- Redirects to the list of top auctions and users page (UI13)\
5- BreadCrumbs to help with navigation\
6- This button redirects to the login page if the user is not logged in, or to the auction creation page otherwise\
7- This Section shows all categories. If you click on one of them, you are redirected to a list of auctions of that category.\
8- The timer shows how long until the auction ends.\
9- Auction Information, redirect to Auction Details Page\
10- Button that will redirect to list of on going auctions Page.\
11- This section shows the auctions that closed recently\
12- Redirect to Auction Details Page\
13- Button that will redirect to list of closed auctions Page.


#### UI08: User Profile
![profile_page](uploads/9565677dbecec0bea7d7db1df0d463c5/profile_page.png)
> **Figure 4: Profile Wireframe**\
1- Visual representation of the user average rating.\
2- Button that will load more reviews of other users.\
3- Editing the profile image will be available to the profile owner.\
4- Editing the description will be available to the profile owner.\
5- Editing the contacts will be available to the profile owner.\
6- Editing the user's name will be available to the profile owner.

#### UI12: List of Auctions
![List_Auctions](uploads/0d0f71662e2fd742c1dafa6e12555248/List_Auctions.png)
> **Figure 5: List of Auctions**\
1- BreadCrumbs to help with navigation\
2- Filters by category\
3- Filters by type\
4- Filters by bid price\
5- Order by price or owner rating\
6- Number of Auctions retrieved\
7- Button that will load more auctions

#### UI15: Auction Details
![auction_page](uploads/23326ed39ce33e0290901d29754f861a/auction_page.png)
> **Figure 6: Auction Wireframe**\
1- Editing the product's name will be available to the auctioneer.\
2- Editing the product's description will be available to the auctioneer.\
3- Editing the product's image will be available to the auctioneer by clicking on it.\
4- Visual representation of a chat box, that upon clicked will allow users to communicate within a singular auction.\
5- Bid button that will be visible for every user, except for the owner of the auction.
---

## Revision history

Changes made to the first submission:

1. 

---

* Afonso Baldo (editor), up202004598@edu.fe.up.pt 
* João Reis, up202007227@edu.fe.up.pt
* Pedro Gomes, up202006322@edu.fe.up.pt
* Rui Pires, up202008252@edu.f.up.pt

GROUP2211, 03/10/2022