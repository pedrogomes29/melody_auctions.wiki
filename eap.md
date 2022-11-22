# EAP: Architecture Specification and Prototype

> Project vision.

## A7: Web Resources Specification

> This artifact documents the  architecture of the web application to be developed, indicating the resources, the properties of each resource, and the format of JSON responses. This specification follow the OpenAPI standard using YAML. It presents the documentation for MelodyAuctions, including the CRUD (create, read, update, delete) operations for each resource.

### 1. Overview

> Identify and overview the modules that will be part of the application.  



<table>
    <tr>
        <td><strong>M01</strong>: Authentication and Profile</td>
        <td>Web Resources directly linked with the user's page, authentication and profile management. Includes the following system features: login/logout, register, view and edit personal information, add balance to the account, delete a profile.  </td>
    </tr>
    <tr>
        <td><strong>M02</strong>: Auctions</td>
        <td>Web resources associated with the auctions and their logic. Includes the following system features: view auctions, create auctions, search for auctions, update auctions information, delete auctions, view a user's auctions </td>
    </tr>
    <tr>
        <td><strong>M03</strong>: Bids</td>
        <td>Web Resources directly linked with the bids and their logic. Includes the following system features: make a bid on an auction, view the list of a bids of a user, view the history of bids of an auction</td>
    </tr>
    <tr>
        <td><strong>M04</strong>: Notifications, Follows, Reviews</td>
        <td>Web Resources directly linked with the notifications, follows, reviews and how they work as a whole. Includes the following system features: see a user's latest notifications, view the reviews made on a user profile, review another user, follow an auction, stop following an auction and view the auctions that a user follows. </td>
    </tr>
    <tr>
        <td><strong>M05</strong>: Admin Area and Reports</td>
        <td>Web resources associated with the admin area and their permissions as well as the reports as a whole. Includes the following system features: view the admin's page, view the reports page which includes various reports made by users, view an individual rep </td>
    </tr>
    <tr>
        <td><strong>M06</strong>: Static/Home pages</td>
        <td>Web resources with static content and home page are associated with this module: about, contact,faq and homepage.</td>
    </tr>
    
</table>


### 2. Permissions

> Define the permissions used by each module, necessary to access its data and features.  

<table>
    <tr>
        <td><strong>PUB</strong></td>
        <td>Public</td>
        <td>Users without privileges.</td>
    </tr>
    <tr>
        <td><strong>USR</strong></td>
        <td>User</td>
        <td>Authenticated users</td>
    </tr>
    <tr>
        <td><strong>OWN</strong></td>
        <td>Owner</td>
        <td>User that are owners of the information (own profile, own auction, ...)</td>
    </tr>
    <tr>
        <td><strong>ADM</strong></td>
        <td>Administrator</td>
        <td>System administrators.</td>
    </tr>
</table>

### 3. OpenAPI Specification

> OpenAPI specification in YAML format to describe the vertical prototype's web resources.

[OpenApi specification](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211/-/blob/main/docs/a7_openapi.yml)

```yaml
openapi: 3.0.0

info:
  version: 1.0.0
  title: 'MelodyAuctions Web API'
  description: 'Web Resources Specification (A7) for MelodyAuctions'

servers:
- url: http://lbaw.fe.up.pt
  description: Production server

externalDocs:
  description: Find more info here.
  url: https://git.fe.up.pt/lbaw/lbaw2223/lbaw2211

tags:
  - name: 'M01: Authentication and Profile'
  - name: 'M02: Auctions'
  - name: 'M03: Bids'
  - name: 'M04: Notifications, Follows, Reviews'
  - name: 'M05: Admin Area and Reports'
  - name: 'M06: Static/Home pages'

paths:
# M01: Authentication and Profile
  /login:
    get:
      operationId: R101
      summary: 'R101: Login Form'
      description: 'Provide login form. Access: PUB'
      tags:
        - 'M01: Authentication and Profile'
      responses:
        '200':
          description: 'Ok. Show log-in UI'
    post:
      operationId: R102
      summary: 'R102: Login Action'
      description: 'Processes the login form submission. Access: PUB'
      tags:
        - 'M01: Authentication and Profile'
 
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email: 
                  type: string 
                password:   
                  type: string
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - email
                - password
                - _token
 
      responses:
        '302':
          description: 'Redirect after processing the login credentials.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to user profile.'
                  value: '/users/{username}'
                302Error:
                  description: 'Failed authentication. Redirect to login form.'
                  value: '/login'
 
  /logout:

    post:
      operationId: R103
      summary: 'R103: Logout Action'
      description: 'Logout the current authenticated used. Access: USR'
      tags:
        - 'M01: Authentication and Profile'
      responses:
        '302':
          description: 'Redirect after processing logout.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful logout. Redirect to login form.'
                  value: '/login'

  /register:
    get:
      operationId: R104
      summary: 'R104: Register Form'
      description: 'Provide new user registration form. Access: PUB'
      tags:
        - 'M01: Authentication and Profile'
      responses:
        '200':
          description: 'Ok. Show sign-up UI'
    post:
      operationId: R105
      summary: 'R105: Create user'
      description: 'Processes the new user registration form submission. Access: PUB'
      tags:
        - 'M01: Authentication and Profile'

      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                firstName:
                  type: string
                lastName:
                  type: string
                email:
                  type: string
                username:
                  type: string
                contact:
                  type: string
                _token:   
                  type: string
                  description: CSRF Token  
                
              required:
                - firstName
                - lastName
                - username
                - email
                - password
                - contact
                - _token

      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to user profile.'
                  value: '/users/{username}'
                302Failure:
                  description: 'Failed authentication. Redirect to login form.'
                  value: '/login'

  /user/{username}:
    get:
      operationId: R106
      summary: 'R106: View user profile'
      description: 'Show the individual user profile. Access: Pub'
      tags:
        - 'M01: Authentication and Profile'
      parameters:
        - in: query
          name: username
          description: id of the user to be desplayed
          schema:
            type: string
          required: true
      responses:
        '200':
          description: 'Ok. user profile'
      
    delete:
      operationId: R107
      summary: 'R107: Delete user'
      description: 'Delete the current authenticated user. Access: OWN ADM'
      tags:
        - 'M01: Authentication and Profile'
      parameters:
        - in: query
          name: username
          description: username of the user
          schema:
            type: string
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - _token
        
      responses:
        '302':
          description: 'Redirect after deleting the user.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successfully deleted user. Redirect to login form.'
                  value: '/auction'
                302Failure:
                  description: 'Failed to delete user. Redirect to user profile.'
                  value: '/users/{username}'
    put:
      operationId: R108
      summary: 'R108: Edit user'
      description: 'Edit the current authenticated user. Access: OWN'
      tags:
        - 'M01: Authentication and Profile'
      parameters:
        - in: query
          name: username
          description: id of the user to be desplayed
          schema:
            type: string
          required: true
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                firstName:
                  type: string
                lastName:
                  type: string
                email:
                  type: string
                username:
                  type: string
                contact:
                  type: string
                description:
                  type: string
                picture:
                  type: string
                  format: binary
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - firstName
                - lastName
                - username
                - email
                - password
                - contact
                - description
                - _token
      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful update of user. Redirect to user profile.'
                  value: '/users/{username}'
                302Failure:
                  description: 'Failed update user. Redirect to user profile.'
                  value: '/users/{username}'
  
  /api/user:
    get:
      operationId: R109
      summary: 'R109: Search Users API'
      description: 'Searches for works and returns the results as JSON. Access: PUB'
      tags:
         - 'M01: Authentication and Profile'
      parameters:
        - in: query
          name: search
          description: String to use for full-text search
          schema:
            type: string
          required: false
      responses:
        '200':
          description: 'Ok. Return json object with users found'
          content:
            application/json:
                schema:
                  type: object
                  properties:
                    username:
                      type: string
                    description:
                      type: string

  /api/user/{username}/balance:
    put:
      operationId: R110
      summary: 'R110: Add user balance'
      description: 'Add value to users balance. Access: OWN'
      tags:
        - 'M01: Authentication and Profile'
      parameters:
        - in: query
          name: username
          description: id of the user to be desplayed
          schema:
            type: string
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                addBalance:
                  type: integer
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - _token
                - addBalance

      responses:
        '200': 
          description: 'Ok. Balance updated.'
        '401':
          description: 'Unauthorized.'


# M02: Auctions

  /auction/create:
    get:
      operationId: R201
      summary: 'R201: Auction Creation Form'
      description: 'Provide new auction creation form. Access: USR'
      tags:
        - 'M02: Auctions'
      responses:
        '200':
          description: 'Ok. Show auction creation UI'
        '302':
          description: 'Redirect because user is not authorized  '
          headers:
            Location:
              schema:
                type: string
              examples:
                302Failure:
                  description: 'Unauthorized. You need to be an admin'
                  value: '/login'

  /auction/{id}/edit:
    get:
      operationId: R202
      summary: 'R202: Auction Update Form'
      description: 'Provide new auction update form. Access: OWN ADM'
      tags:
        - 'M02: Auctions'
      parameters:
        - in: query
          name: id
          description: id of the auction to be edited
          schema:
            type: integer
          required: true
      responses:
        '200':
          description: 'Ok. Show auction edit UI'
        '403':
          description: 'You must be the auction owner or an admin'
    

  /auction/{id}/updatePhoto:
    post:
      operationId: R211
      summary: 'R211: Update auction photo'
      description: 'Update auction photo. Access: OWN ADM'
      tags:
        - 'M02: Auctions'
      parameters:
        - in: query
          name: id
          description: id of the auction whose photo is to be changed
          schema:
            type: integer
          required: true
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                photo:
                  type: string
                  format: binary
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - _token
                - photo
    
      responses:
        '302':
          description: 'Redirect after processing the new auction photo.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful update. Redirect to auction UI.'
                  value: '/auction/{id}/edit'
                302Failure:
                  description: 'Failed update. Redirect to auction UI.'
                  value: '/auction/{id}/edit'

  /auction/{id}:
    get:
      operationId: R205
      summary: 'R203: View auction'
      description: 'Show the individual auction. Access: PUB'
      tags:
        - 'M02: Auctions'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: Numeric ID of the auction to get
            
      responses:
        '200':
          description: 'Ok. Show view Auction UI'
        '404':
          description: 'Auction Not found'
    put:
      operationId: R204
      summary: 'R204: Auction Update'
      description: 'Processes the auction update form . Access: OWN ADM'
      tags:
        - 'M02: Auctions'
      parameters:
        - in: query
          name: id
          description: id of the auction to be edited
          schema:
            type: integer
          required: true
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                name:
                  type: string
                startDate:
                  type: string
                startPrice:
                  type: number
                minBidDif:
                  type: number
                photo:
                  type: string
                  format: binary
                description:
                  type: string
                categoryId:
                  type: integer
                manufactorId:
                  type: integer
                  
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - _token
                - name
                - startDate
                - startPrice
                - minBidDif
                - photo
                - description
                - categoryId
                - manufactorId
      responses:
        '302':
          description: 'Redirect after processing the new auction.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful update. Redirect to auction UI.'
                  value: '/auction/{id}/edit'
                302Failure:
                  description: 'Failed update. Redirect to auction UI.'
                  value: '/auction/{id}/edit'

    delete:
      operationId: R204
      summary: 'R205: Delete auction'
      description: 'Delete auction. Access: OWN ADM'
      tags:
        - 'M02: Auctions'
      parameters:
        - in: query
          name: id
          description: id of the auction to be deleted
          schema:
            type: integer
          required: true
      
      requestBody:
              required: true
              content:
                application/x-www-form-urlencoded:
                  schema:
                    type: object
                    properties:
                      _token:   
                        type: string
                        description: CSRF Token
                    required:
                      - _token
      responses:
        '302':
          description: 'Redirect after deleting auction.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful deletion. Redirect to / page'
                  value: '/'
                302Failure:
                  description: 'Failed to delete auction. Redirect to Auction UI.'
                  value: '/auction/{id}/edit'
      
  /auction:
    get:
      operationId: R206
      summary: 'R206: View auctions'
      description: 'Show auctions. Access: PUB'
      tags:
        - 'M02: Auctions'
      parameters:
        - in: query
          name: type
          description: type of auction (uninitiated,active or closed)
          schema:
            type: string
          required: false
        - in: query
          name: search
          description: String to use for full-text search
          schema:
            type: string
          required: false
        - in: query
          name: categoryId
          description: id of the category of the auction
          schema:
            type: integer
          required: false
        - in: query
          name: minPrice
          description: minimum bid price
          schema:
            type: integer
          required: false
        - in: query
          name: maxPrice
          description: maximum bid price
          schema:
            type: integer
          required: false
        - in: query
          name: order
          description: Order to be used displaying auctions
          schema:
            type: string
          required: false
      responses:
        '200':
          description: 'Ok. Show view Auctions UI'
    post:
      operationId: R207
      summary: 'R207: Auction Creation'
      description: 'Processes the new auction creation form submission. Access: OWN'
      tags:
        - 'M02: Auctions'
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                name:
                  type: string
                startDate:
                  type: string
                startPrice:
                  type: number
                minBidDif:
                  type: number
                photo:
                  type: string
                  format: binary
                description:
                  type: string
                categoryId:
                  type: integer
                manufactorId:
                  type: integer
                _token:   
                        type: string
                        description: CSRF Token
              required:
                - name
                - startDate
                - startPrice
                - minBidDif
                - description
                - categoryId
                - manufactorId
                - _token

      responses:
        '302':
          description: 'Redirect after processing the new auction.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful addition. Redirect to auction UI.'
                  value: '/auction/{id}'
                302Failure:
                  description: 'Failed creation. Redirect to auction creation form.'
                  value: '/auction/create'

  /api/auction_json:
    get:
      operationId: R208
      summary: 'R208: Search Auctions JSON API'
      description: 'Searches for auctions and returns the results as JSON. Access: PUB'
      tags:
        - 'M02: Auctions'
      parameters:
        - in: query
          name: search
          description: String to use for full-text search
          schema:
            type: string
          required: false
      responses:
        '200':
          description: 'Ok. Return json object with users found'
          content:
            application/json:
                schema:
                  type: object
                  properties:
                    name:
                      type: string
                    description:
                      type: string
                    id:
                      type: integer


  /api/auction_html:
    get:
      operationId: R209
      summary: 'R209: Search Auctions HTML API'
      description: 'Searches for auctions and returns the results as HTML. Access: PUB'
      tags:
        - 'M02: Auctions'
      parameters:
        - in: query
          name: type
          description: type of auction (uninitiated,active or closed)
          schema:
            type: string
          required: false
        - in: query
          name: search
          description: String to use for full-text search
          schema:
            type: string
          required: false
        - in: query
          name: categoryId
          description: id of the category of the auction
          schema:
            type: integer
          required: false
        - in: query
          name: minPrice
          description: minimum bid price
          schema:
            type: integer
          required: false
        - in: query
          name: maxPrice
          description: maximum bid price
          schema:
            type: integer
          required: false
        - in: query
          name: order
          description: Order to be used displaying auctions
          schema:
            type: string
          required: false
      responses:
        '200':
          description: 'Ok. Return html with auctions found'
          content:
            text/html:
                schema:
                  format: html
                  example: '<div class="row row-cols-1 row-cols-md-3 g-4 flex-grow-1">
                              <div class="col">
                                <div class="card m-5"  id="auction-12" >
                                    <p class="countdown card-text ms-4 mt-4 p-2 h5"> </p>
                                    <p hidden class="enddate">1999-01-08 04:05:06</p>
                                    <div class="text-center">
                                      <img src="example_img"/>
                                    </div>
                                    <div class="card-body">
                                        <h3 class="card-title text-center">piano</h3>
                                        <p class="card-text font-weight-bold h4">Current Bid</p>
                                        <p class="card-text h5">120€</p>
                                    </div>
                                </div>
                              </div>
                            <div>
                            <div id="auctions-footer">
                              <button id="load-more" type="button">Load more</button>
                              <footer class="ms-4 h3 mt-5">Showing 10 of 50 results</footer>
                            </div>'
    
  /user/{username}/auction:
    get:
      parameters:
        - in: query
          name: username
          description: username whose auctions are to be shown
          schema:
            type: string
          required: true
      operationId: R210
      summary: 'R210: View user auctions'
      description: 'Show user auctions. Access: USR'
      tags:
        - 'M02: Auctions'
      responses:
        '200':
          description: 'Ok. View user auctions UI'

# M03: Bids
  /api/auction/{id}/bid:
    post:
      operationId: R301
      summary: 'R301: Make bid'
      description: 'Authenticated user submits a bid. Access: USR'
      tags:
        - 'M03: Bids'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true 
          description: Numeric ID of the auction to bid
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                value:         
                  type: number
                  description: Bid value
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - value
                - _token
      
      responses:
        '302':
          description: 'Redirecting to Auction Page'
        '404':
          description: 'Auction Not Found'

    get:
      operationId: R302
      summary: 'R302: View the auction past bids'
      description: 'Show the historic of bids of an auction. Access: PUB'
      tags:
        - 'M03: Bids'

      parameters:
        - in: query
          name: id 
          description: Numeric ID of the auction to list bids
          schema:
            type: integer
          required: true  
        - in: query
          name: offset 
          description: Offset of the bids to lists (show 10 bids per page)
          schema:
            type: integer
          required: false 
      responses:
        '200':
          description: 'List of bids'
          content:
            text/html:
              schema:
                format: html
                example: '<a href="#" class="list-group-item list-group-item-action " aria-current="true">
                            <div class="d-flex w-100 justify-content-between">

                              <h5 class="mb-1">Eugenie Saint</h5>
                              <small>2022-11-17 12:00:00.321</small>
                            </div>
                            <p class="mb-1">20€</p>
                          </a>'
        '404':
          description: 'Auction Not Found'
           

# M04: Notifications, Follows, Reviews

  /api/notification/{n}:
    get:
      operationId: R401
      summary: 'R401: Latests Notifications '
      description: 'Show the Lastests n Notification. Access: USR'
      tags:
        - 'M04: Notifications, Follows, Reviews'
      parameters:
        - in: query
          name: n 
          description: number of notifications to be shown
          schema:
            type: integer
          required: true 
      responses:
        '200':
          description: 'Ok. Send latests notifications'
          content:
            application/json:
                schema:
                  type: object
                  properties:
                    date:
                      type: string
                    description:
                      type: string
                    auctionId:
                      type: integer
                    bidId:
                      type: integer
        '401':
          description: 'Unauthorized. You need to login first'

  
  /user/{username}/review:
    get:
      operationId: R402
      summary: 'R402: View user reviews'
      description: 'Show the individual user reviews. Access: USR'
      tags:
        - 'M04: Notifications, Follows, Reviews'
      parameters:
        - in: query
          name: username
          description: username of the reviews to be shown
          schema:
            type: string
          required: true 
      responses:
        '200':
          description: 'Ok. Show user reviews'
        '302':
          description: 'Redirect because user is not authorized  '
          headers:
            Location:
              schema:
                type: string
              examples:
                302Failure:
                  description: 'Unauthorized. You need to be an admin'
                  value: '/login'  
    post:
      operationId: R403
      summary: 'R403: Create user review'
      description: 'Create a review for the user. Access: USR'
      tags:
        - 'M04: Notifications, Follows, Reviews'
      parameters:
        - in: query
          name: username
          description: username of the reviews to be shown
          schema:
            type: string
          required: true 
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                rating:          # <!--- form field name
                  type: integer
                comment:    # <!--- form field name
                  type: string
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - rating
                - comment
                - _token
      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful review of user. Redirect to review.'
                  value: '/users/{username}/reviews/{review_id}'
                302Failure:
                  description: 'Failed review of user. Redirect to user profile.'
                  value: '/users/{username}'

  /api/follow:
    post:
      operationId: R404
      summary: 'R404: Follow an auction'
      description: 'Authenticated user follows an auction. Access: USR'
      tags:
        - 'M04: Notifications, Follows, Reviews'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                auctionid:
                  type: integer
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - auctionid
                - _token
      responses:
        '201':
          description: 'Successfully followed auction'
        '500':
          description: 'Something unexpected happened'
    delete:
      operationId: R405
      summary: 'R405: Stop following an auction'
      description: 'Authenticated user stops following an auction. Access: USR'
      tags:
        - 'M04: Notifications, Follows, Reviews'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                auctionid:
                  type: integer
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - auctionid
                - _token
      responses:
        '201':
          description: 'Successfully followed auction'
        '500':
          description: 'Something unexpected happened'


  /user/{username}/follow:
    get:
      operationId: R406
      summary: 'R406: View auctions that user follows'
      description: 'Show the auctions that the user follows. Access: USR'
      tags:
        - 'M04: Notifications, Follows, Reviews'
      parameters:
        - in: query
          name: username
          description: username of the followed auctions to be shown
          schema:
            type: string
          required: true 
      responses:
        '200':
          description: 'Ok. Show auctions being followed UI'
# M05: Admin Area and Reports
    
  /admin/{id}:
    get:
      operationId: R501
      summary: 'R501: Admin Page'
      description: 'Admin page to manage the web aplication. Access: ADM'
      tags:
        - 'M05: Admin Area and Reports'
      parameters:
        - in: query
          name: id
          description: id of the admin whose page is to be shown
          schema:
            type: integer
          required: true 
      responses:
        '200':
          description: 'Ok. Show admin page'
        '302':
          description: 'Redirect because user is not authorized  '
          headers:
            Location:
              schema:
                type: string
              examples:
                302Failure:
                  description: 'Unauthorized. You need to be an admin'
                  value: '/admin/login'
  
  /admin/{adminid}/auctions/{auctionid}:
    get:
      operationId: R502
      summary: 'R502: Admin Auction Page'
      description: 'Admin page to manage the web aplication. Access: ADM'
      tags:
        - 'M05: Admin Area and Reports'
      parameters:
        - in: query
          name: adminid
          description: id of the admin
          schema:
            type: integer
          required: true 
        - in: query
          name: auctionid
          description: id of the auction
          schema:
            type: integer
          required: true   
      responses:
        '200':
          description: 'Ok. Show admin auction page'
        '302':
          description: 'Redirect because user is not authorized  '
          headers:
            Location:
              schema:
                type: string
              examples:
                302Failure:
                  description: 'Unauthorized. You need to be an admin'
                  value: '/admin/login'
    
    put:
      operationId: R506
      summary: 'R506: Admin Edit Auction'
      description: 'Admin edit auction. Access: ADM'
      tags:
        - 'M05: Admin Area and Reports'
      parameters:
        - in: query
          name: adminid
          description: id of the admin
          schema:
            type: integer
          required: true 
        - in: query
          name: auctionid
          description: id of the auction
          schema:
            type: integer
          required: true  
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                title:
                  type: string
                description:
                  type: string
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - title
                - description
                - _token
      responses:
        '302':
          description: 'Redirect after processing the new auction information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful edit of auction. Redirect to admins auction edit UI .'
                  value: '/auctions/{auctionid}/auctions/{auctionid}'
                302Failure:
                  description: 'Failed edit of auction. Redirect to admin auction page.'
                  value: '/admin/{adminid}/auctions/{auctionid}'
    delete: 
      operationId: R507
      summary: 'R507: Admin Delete Auction'
      description: 'Admin delete auction. Access: ADM'
      tags:
        - 'M05: Admin Area and Reports'
      parameters:
        - in: query
          name: adminid
          description: id of the admin
          schema:
            type: integer
          required: true 
        - in: query
          name: auctionid
          description: id of the auction
          schema:
            type: integer
          required: true 
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - _token
      responses:
        '302':
          description: 'Redirect after processing the new auction information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful delete of auction. Redirect to admins auction page .'
                  value: '/admin/{adminid}/auctions'
                302Failure:
                  description: 'Failed delete of auction. Redirect to admin auction page.'
                  value: '/admin/{adminid}/auctions/{auctionid}'
  /admin/{adminid}/auctions/{auctionid}/default_image:
    post:
      operationId: R508
      summary: 'R508: Admin Set Default Image'
      description: 'Admin set default image. Access: ADM'
      tags:
        - 'M05: Admin Area and Reports'
      parameters:
        - in: query
          name: adminid
          description: id of the admin
          schema:
            type: integer
          required: true 
        - in: query
          name: auctionid
          description: id of the auction
          schema:
            type: integer
          required: true 
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                imageid:
                  type: integer
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - imageid
                - _token
      responses:
        '302':
          description: 'Redirect after processing the new auction information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful set default image of auction. Redirect to admins auction edit UI .'
                  value: '/admin/{adminid}/auctions/{auctionid}'
                302Failure:
                  description: 'Failed set default image of auction. Redirect to admin auction page.'
                  value: '/admin/{adminid}/auctions/{auctionid}'
    

  /admin/report:
    get:
      operationId: R502
      summary: 'R502: Get reports Page'
      description: 'Get Reports Page. Access: ADM'
      tags:
        - 'M05: Admin Area and Reports'
      parameters:
        - in: query
          name: state 
          description: state of the reports
          schema:
            type: string
          required: false
        - in: query
          name: reporterid
          description: Id of the users that report
          schema:
            type: integer
          required: false
        - in: query
          name: reportedId
          description: id of the user that is being reported
          schema:
            type: integer
          required: false
        - in: query
          name: minDate
          description: Min date of the Report
          schema:
            type: string
          required: false
        - in: query
          name: maxDate
          description: Max date of the Report
          schema:
            type: string
          required: false
        - in: query
          name: order
          description: Order to be used displaying reports
          schema:
            type: string
          required: false
      responses:
        '200':
          description: 'Ok. Show reports found'
        '302':
          description: 'Redirect because user is not authorized  '
          headers:
            Location:
              schema:
                type: string
              examples:
                302Failure:
                  description: 'Unauthorized. You need to be an admin'
                  value: '/admin/login'

  /admin/report/{id}:
    get:
      operationId: R504
      summary: 'R504: Show Report Page'
      description: 'Show page of a single report. Access: ADM'
      tags:
        - 'M05: Admin Area and Reports'
      parameters:
        - in: query
          name: id
          description: id of the admin
          schema:
            type: integer
          required: true 
      responses:
        '200':
          description: 'Ok. Show report page'
        
        '302':
          description: 'Redirect because user is not authorized  '
          headers:
            Location:
              schema:
                type: string
              examples:
                302Failure:
                  description: 'Unauthorized. You need to be an admin'
                  value: '/admin/login'

        '404':
          description: 'Report Not Found'
    put:
      operationId: R503
      summary: 'R503: Edit report page'
      description: 'Updates the state of the report. Access: ADM'
      tags:
        - 'M05: Admin Area and Reports'
      parameters:
        - in: query
          name: id
          description: id of the admin
          schema:
            type: integer
          required: true 
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                state:
                  type: string
                reportid:
                  type: integer
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - _token
      responses:
        '302':
          description: 'Redirect because it is an unauthorized user '
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Report successfully updated'
                  value: '/admin/report/{id}'
                302Failure:
                  description: 'Unauthorized. You need to be an admin'
                  value: '/admin/login'

  /user/{username}/report:
    post:
      operationId: R505
      summary: 'R505: Report user'
      description: 'Report a user. Access: USR'
      tags:
        - 'M05: Admin Area and Reports'
      parameters:
        - in: query
          name: username
          description: username of the user to report
          schema:
            type: string
          required: true 
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                reason:
                  type: string
                _token:   
                  type: string
                  description: CSRF Token
              required:
                - reason
                - _token
      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful report of user. Redirect to user profile.'
                  value: '/users/{username}'
                302Failure:
                  description: 'Failed report of user. Redirect to user profile.'
                  value: '/users/{username}'

  
  
# M06: Static/Home pages

  /contact-us:
    get:
      operationId: R601
      summary: 'R601: Contact Us'
      description: 'Contact Us page. Access: Pub'
      tags:
        - 'M06: Static/Home pages'
      responses:
        '200':
          description: 'Ok. Show log-in UI'
  /FAQ:
    get:
      operationId: R602
      summary: 'R602: FAQ'
      description: 'Frequently Asked Questions Page. Access: PUB'
      tags:
        - 'M06: Static/Home pages'
      responses:
        '200':
          description: 'Ok. Show log-in UI'

  /about:
    get:
      operationId: R603
      summary: 'R603: About'
      description: 'About page. Access: PUB'
      tags:
        - 'M06: Static/Home pages'
      responses:
        '200':
          description: 'Ok. Show log-in UI'

  /:
    get:
      operationId: R604
      summary: 'R604: Home page'
      description: 'Home page. Access: PUB'
      tags:
        - 'M06: Static/Home pages'
      responses:
        '200':
          description: 'Ok. Show log-in UI'

```

---
# A8: Vertical Prototype
The Vertical Prototype includes the implementation of the features marked as necessary (with an asterisk) in the common and theme requirements documents. This artifact aims to validate the architecture presented, also serving to gain familiarity with the technologies used in the project.
## 1. Implemented Features
### 1.1. Implemented User Stories
The user stories that were implemented in the prototype are described in the following table.

| User Story | Name | Priority | Descritpion |
| ---------- | ---- | -------- | ----------- |
|US.001|Sign-in|high|As a Visitor, I want to authenticate into the system, so that I can access privileged information|
|US.002|Sign-up|high|As a Visitor, I want to register myself into the system, so that I can authenticate myself into the system|
|US.101| View Active Auctions | high |As a User, I want to view active auctions, so that I can see if there's any in which I want to participate or just for entertainment|
|US.102|View User Profiles | high | As a User, I want to see view user profiles, so that I can see the trustability of others and see who's bidding in what items. |
|US.103|Browse Auctions by Category|high|As a User, I want to browse auctions by category, so that I can only see the specific group of items that interest me|
|US.104|Search Auctions | high | As a User, I want to search auctions, so that I look for only a very restrained group of items or even only a specific item. |
|US.105|Search Users|high|As a User, I want to search other users' profiles, so that I can look into their info and contacts.|
|US.201|Create Auction|high|As an Authenticated User, I want to create auctions, so that others can see the instrument I'm auctioning and  bid on it|
|US.202|Follow Auction|high|As an Authenticated User, I want to follow an auction, so that I can group my favorite auctions.|
|US.203|View Followed Auctions|high|As an Authenticated User, I want to view followed auctions, so that I can keep track of my favorite auctions.|
|US.205|View my Auctions|high|As an Authenticated User, I want to view my auctions, so that I can see who is biding on them or if they need to be updated|
|US.206|Add Credit to Account|high|As an Authenticated User, I want to add credit to my account, so that I have funds to bid on auctions|
|US.207|Bid on Auction|high|As an Authenticated User, I want to bid on an auction, so that I can participate on auctions and buy items|
|US.209|Edit Profile|high|As an Authenticated User, I want to be able to edit information about my profile so that my profile is always up to date.|
|US.301|View Auction Bidding History|high|As a Bidder, I want to view an auction bidding history so that I can keep track of the increase in the bidding values|
|US.401|Edit Auction|high|As an Auction Owner, I want to edit an auction, so that I can change its details.
|US.403|Cancel Auction|high|As an Auction Owner, I want to cancel an auction so that I have a way of changing my mind if I desire.|
|US.603|Administer User Accounts (search, view, edit, create)|high|As an Administator, I want to manage users, so I can edit inappropirate information|

### 1.2. Implemented Web Resources

#### Module M01: Authentication and Individual Profile

|Web Resource Reference|URL|
|----------------------|---|
|R101: Login Form|GET /login|
|R102: Login Action|POST /login|
|R103: Logout Action|POST /logout|
|R104: Register Form|GET /register|
|R105: Register Action|POST /register|
|R106: View Profile|GET /user/{username}|
|R107: Edit Profile Form| GET /user/{username}|
|R108: Edit Profile Action| PUT /user/{username}|

#### Module M02: Auctions

|Web Resource Reference|URL|
|----------------------|---|
|R201: View Auction|GET /auction/{auction_id}|
|R202: Edit Auction Photo Action|POST /auction/{auction_id}/updatePhoto|
|R203: Edit Auction Action|PUT /auction/{auction_id}|
|R204: Delete Auction Action|DELETE /auction/{auction_id}|
|R205: Create Auction Form|GET auction/create|
|R206: Create Auction Action|POST auction|

#### Module M03: Bids
|Web Resource Reference|URL|
|----------------------|---|
|R301: View auction bidding history|GET /api/auction/{auction_id}/bid|
|R302: Bid on an auction|POST /api/auction/{auction_id}/bid|

#### Module M04: Notifications, Follows, Reviews
|Web Resource Reference|URL|
|----------------------|---|
|R401: Follow an auction|POST /api/follow|
|R402: Unfollow an auction|DELETE /api/follow|
|R403: See user's followed auctions|GET /user/{username}/follow|

#### Module M05: Admin Area and Reports
|Web Resource Reference|URL|
|----------------------|---|
|R501: Admin Login Form|GET /admin/login|
|R502: Admin Login Action|POST /admin/login|
|R503: Admin Logout Action|POST /admin/logout|

#### Module M06: Static/Home pages
|Web Resource Reference|URL|
|----------------------|---|
|View Home Page|GET /|

...

> Module M02: Module Name  

...

### 2. Prototype

> URL of the prototype plus user credentials necessary to test all features.  
[Prototype ](https://lbaw2211.lbaw.fe.up.pt/)
Users:
email: esaint4@gmail.com
password: 123456

email: 
password: 

email: 
password: 


> Link to the prototype source code in the group's git repository.  
[Prototype Code ](https://lbaw2211.lbaw.fe.up.pt/)

---


## Revision history

Changes made to the first submission:
1. Item 1

***
GROUP2211, 22/11/2022
 
* Afonso Baldo, up202004598@edu.fe.up.pt 
* João Reis, up202007227@edu.fe.up.pt
* Pedro Gomes, up202006322@edu.fe.up.pt
* Rui Pires (editor), up202008252@edu.fe.up.pt
