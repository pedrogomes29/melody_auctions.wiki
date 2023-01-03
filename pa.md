# PA: Product and Presentation

> The future of online auctions. From music lovers to musicians. Bid and Auction your favorite musical instruments.

## A9: Product

> This artefact is the final product.

> Welcome to our website, the premier destination for finding and bidding on the best musical instruments from around the world. Our user-friendly platform allows you to easily browse and bid on a wide selection of instruments, as well as leave reviews and ratings and communicate with sellers.  Start bidding on your dream instrument today and take your music to the next level.

### 1. Installation

> Link to the release with the [final version](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/tree/PA) of the source code in the group's Git repository.

> Docker command to start the image available at the group's GitLab Container Registry using the production database: <br>
docker run -it -p 8000:80 --name=lbaw2211 -e DB_DATABASE="lbaw2211" -e DB_SCHEMA="lbaw2211" -e DB_USERNAME="lbaw2211" -e DB_PASSWORD="opMRepEA" git.fe.up.pt:5050/lbaw/lbaw2223/lbaw2211

### 2. Usage

> URL to the product: [lbaw2211.lbaw.fe.up.pt](https://lbaw2211.lbaw.fe.up.pt/)  

#### 2.1. Administration Credentials

> Administration URL: [URL  ](https://lbaw2211.lbaw.fe.up.pt/admin/login)

| Email | Password |
| -------- | -------- |
| lbartosh@123.com    | 123456 |

#### 2.2. User Credentials

| Type          | Username  | Password |
| ------------- | --------- | -------- |
| basic account | esaint4@gmail.com    | 123456 |
| basic account | rui@gmail.com    | 123456 |
| basic account | pedro@gmail.com    | 123456 |

### 3. Application Help

>We implemented error messages to help the user understand where he made a mistake.
For example when a user tries to create an auction with a Start Date in the past a message is shown to the user so he can understand what went wrong:
Besides that, the bid button is disable when you are in an auction that you own. Although we also check in the backend if the user trying to bid is the owner.
We also have an contact us, so the users can get in touch if they have questions.  


### 4. Input Validation

> We implemented a few examples of client side and also server side input validation.
> Examples of client side validation of input is for example when a client tries to register an account without email, there's a validation on the client side, because in the html register form there is a required attribute on the email input.
> An example of server side validation is if a client tried to register an account with an already used email, this will cause the backend to infer that this happened, sending an error log to the user, informing him that email is already registered.

### 5. Check Accessibility and Usability

[Accessability](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/usability_accessability/accessability_sapo.pdf)
[Usability](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/usability_accessability/usability_sapo.pdf)

### 6. HTML & CSS Validation

#### HTML Validation

[/](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/about_us_html_validation.pdf)

[/auction](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/list_auctions_html_validation.pdf)

[/user/{username}](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/user_profile_html_validation.pdf)

[/forgot-password](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/recover_password_html_validation.pdf)

[/login](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/login_html_validation.pdf)

[/register](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/register_html_validation.pdf)

[/auction/create](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/create_auction_html_validation.pdf)

[/contact-us](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/contact_us_html_validation.pdf)

[/about-us](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/about_us_html_validation.pdf)

[/admin/{username}](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/admin_dashboard_html_validation.pdf)

[/admin/login](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/admin_login_html_validation.pdf)

[/auction/{id}](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/auction_html_validation.pdf)

[/category/{id}/edit](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/category_update_html_validation.pdf)

[/category/create](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/html_validation/category_creation_html_validation.pdf)

#### CSS Validation

[about_us](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/css_validation/aboutuscss.pdf)

[admin](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/css_validation/admincss.pdf)

[app](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/css_validation/appcss.pdf)

[auction](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/css_validation/auctioncss.pdf)

[auctions](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/css_validation/auctionscss.pdf)

[contact](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/css_validation/contactcss.pdf)

[edit_auction](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/css_validation/edit_auctionscss.pdf)

[index](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/css_validation/indexcss.pdf)

[milligram_min](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/css_validation/milligram_min_css.pdf)

[profile](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/css_validation/profilecss.pdf)

[register](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/css_validation/registercss.pdf)

[review](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/css_validation/reviewcss.pdf)

### 7. Revisions to the Project

> The reports used to be made on auctions, now they are made on users.


### 8. Web Resources Specification

> Updated OpenAPI specification in YAML format to describe the final product's web resources.

[a9_openapi.yaml](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/a7_openapi.yml)


### 9. Implementation Details

#### 9.1. Libraries Used

##### Javascript

###### Laravel Echo and pusher-js
[Laravel Echo documentation](https://github.com/laravel/echo)
[pusher-js documentation](https://github.com/pusher/pusher-js)
Laravel Echo for easier manipulation/subscription of channels and listening for events broadcasts. pusher-js for integration with Pusher.
[Lines 130+ have an example](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/webapp/resources/assets/js/app.js)

##### PHP

###### Socialite
[Documentation](https://github.com/laravel/socialite)
Socialite provides a really helpful abstraction for interacting with OAuth authentication, more specifically with Google in this project.
[Examples of use in the SocialAuthController.php file](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/webapp/app/Http/Controllers/API/SocialAuthController.php)

###### Pusher
[Documentation](https://pusher.com/)
To allow the use of web-sockets for real-time updates due to server events. Examples of these types of events would be notifications, new bids on an auction and messages sent to a live chat.
[The broadcastOn method is an example](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/webapp/app/Events/NewBid.php)


#### 9.2 User Stories

> This subsection should include all high and medium priority user stories, sorted by order of implementation. Implementation should be sequential according to the order identified below. 
>
> If there are new user stories, also include them in this table. 
> The owner of the user story should have the name in **bold**.
> This table should be updated when a user story is completed and another one started. 

| US Identifier | Name    | Module | Priority                       | Team Members               | State  |
| ------------- | ------- | ------ | ------------------------------ | -------------------------- | ------ |
|  US001          | Sign-in | Visitor | High | **Rui Pires**   |  100%  |
|  US002          | Sign-up | Visitor | High | **Rui Pires**               |   100%  | 
|  US021          | OAuth API Sign-up | Visitor | Low | **Rui Pires**|   100%  | 
|  US022          | OAuth API Sign-in | Visitor | Low | **Rui Pires**  | 100%  | 
|  US101          | View Active Auctions | User | High | **Pedro Gomes**   |  100%  |
|  US102          | View User Profiles | User | High | **Rui Pires & Afonso Baldo**               |   100%  | 
|  US103          | Browse Auctions by Category | User | High | **Pedro Gomes**|   100%  | 
|  US104          | Search Auctions | User | High | **Pedro Gomes**  | 100%  | 
|  US105          | Search Users | User | High | **Pedro Gomes**  | 100%  |
|  US121 | Browse Auctions by price range | User | High | **Afonso Baldo**  | 100%  |
|  US122| Order by current bidding price | User | Low | **Afonso Baldo**  | 100%  |
|  US123| Order by auction owner rating | User | Low | **Afonso Baldo**  | 100%  |
|  US124| View the users with the most auctions | User | Low |   | 0%  |
|  US125| View the most expensive auctions ever done | User | Low |   | 0%  |
|US201|Create Auction|Authenticated User|High| **Afonso Baldo**|100%|
|US202|Follow Auction|Authenticated User|High| **Rui Pires**|100%|
|US203|View Followed Auctions|Authenticated User|High| **Rui Pires**|100%|
|US204|View My Bidding History|Authenticated User|High| **Afonso Baldo**|100%|
|US205|View My Auctions|Authenticated User|High| **Rui Pires**|100%|
|US206|Add Credit to Account|Authenticated User|High| **Rui Pires**|100%|
|US207|Bid on Auction|Authenticated User|High| **Afonso Baldo**|100%|
|US208|Log out|Authenticated User|High| **Rui Pires**|100%|
|US209|Edit Profile|Authenticated User|High| **Rui Pires**|100%|
|US2010|Delete my Profile|Authenticated User|High| **Rui Pires**|100%|
|US2011|View my Profile|Authenticated User|High| **Rui Pires**|100%|
|US211|Report Authenticated User|Authenticated User|Medium| **João Reis**|100%|
|US221|Use paypal as payment method|Authenticated User|Low| |0%|
|US222|LiveChat|Authenticated User|Low| **Pedro Gomes**|100%|
|  US301| View Auction Bidding History | Bidder | High |  **Afonso Baldo** | 100%  |
|  US302| Rate Seller | Bidder | Medium |  **Rui Pires** | 100%  |
|  US401| Edit Auction | Auction Owner | High |  **João Reis** | 100%  |
|  US402| Manage Auction Status | Auction Owner | High |  **João Reis & Afonso Baldo** | 100%  |
|  US403| Cancel Auction | Auction Owner | High |  **João Reis** | 100%  |
|  US501| New Bid on Owned or Participating Auction | Notifications | High |  **Pedro Gomes** | 100%  |
|  US502| Owned or Participating Auction Ending | Notifications | High |  **Pedro Gomes** | 100%  |
|  US503| Owned or Participating Auction Ended | Notifications | High |  **Pedro Gomes** | 100%  |
|  US504| Owned or Followed Auction Canceled | Notifications | High |  **Pedro Gomes** | 100%  |
|  US505| Owned or Participating Auction Winner | Notifications | High |  **Pedro Gomes** | 100%  |
|  US601| Manage Auction | Administrator | High |  **João Reis** | 100%  |
|  US602| Cancel Auction | Administrator | High |  **João Reis** | 100%  |
|  US603| Administer User Accounts (search, view, edit, create) | Administrator | High |  **João Reis** | 100%  |
|  US611| Manage Auction Reports | Administrator | Medium |  **João Reis** | 100%  |
|  US612| Manage Categories | Administrator | Medium |  **Pedro Gomes** | 100%  |

## A10: Presentation
 
> This artefact is the presentation of our product 

### 1. Product presentation


>Our website is a platform for auctions and bids on a wide range of musical instruments. Whether you're a musician looking to upgrade your equipment or a collector seeking rare and unique pieces, our site has something for everyone.

> Our main features include the ability to easily put a musical instrument up for auction, as well as the option to place bids on items that are up for auction. We also have a search function that allows users to easily find specific instruments or browse through different categories.

> URL to the product: https://lbaw2211.lbaw.fe.up.pt  

> Slides used during the presentation should be added, as a PDF file, to the group's repository and linked to here.


### 2. Video presentation

> Screenshot of the video plus the link to the lbawYYgg.mp4 file.

> - Upload the lbaw2211.mp4 file to Moodle.
> - The video must not exceed 2 minutes.


---


## Revision history

Changes made to the first submission:
1. Changed OpenAPI routes
2. Changed Database (e.g. categories now have images, added a table to represent the many to many relation between authenticated_users and)
3. Add code link

GROUP2211, 03/01/2022
 
* Afonso Baldo, up202004598@edu.fe.up.pt
* João Reis, up202007227@edu.fe.up.pt
* Pedro Gomes, up202006322@edu.fe.up.pt
* Rui Pires (editor), up202008252@edu.fe.up.pt