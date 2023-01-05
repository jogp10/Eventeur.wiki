# PA: Product and Presentation

Eventeur is the newest web platform for event management, helping users create and schedule events in a practical and simple way. With this tool, you will never miss an event again.

## A9: Product

Our event website is a comprehensive platform for event planning and management. With our easy-to-use tools, users can create and customize their events, including setting the date, location, and capacity. They can also add a banner image and description to help promote their event. In addition to event creation, our platform also offers a range of features to help event organizers manage their events. These include the ability to view attendee lists, send notifications to attendees, and track event performance. Our goal is to make the process of planning and hosting events as straightforward and hassle-free as possible.

Our vision is to become the go-to destination for all event planning needs, connecting organizers with attendees in a simple and intuitive way. We are constantly working to improve our platform and add new features to enhance the user experience.

### 1. Installation

URL to the source code: [Repository](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/tree/PA) URL to release: [Release](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/releases/PA)

#### Docker Command

```
docker-compose up
docker login git.fe.up.pt:5050
docker run -it -p 8000:80 --name=lbaw2224 -e DB_DATABASE=lbaw2224 -e DB_USERNAME=lbaw2224 -e DB_PASSWORD=HPDfPrHy git.fe.up.pt:5050/lbaw/lbaw2223/lbaw2224
```

### 2. Usage

URL to the product: http://lbaw2224.lbaw.fe.up.pt

#### 2.1. Administration Credentials

Administration URL: https://lbaw2224.lbaw.fe.up.pt/admin

| Username | Password |
|----------|----------|
| admin1@fe.up.pt | admin1 |

#### 2.2. User Credentials

| Type | Username | Password |
|------|----------|----------|
| basic account | johndoe@fe.up.pt | johndoe |
| event manager | johndoe@fe.up.pt | johndoe |

### 3. Application Help

We used placeholders and labels on forms to help guide our users. ![Help](uploads/1c177ac6c7099634823aeb3277bf4b45/Screenshot_from_2023-01-03_23-50-45.png)

### 4. Input Validation

Inputs are validated using HTML and PHP validators. For example, when creating an event, the user is required to fill in the name, description, location, date, and time of the event. If the user tries to create an event without filling in any of these fields, the server will return an error message.

![Client Side](uploads/5393ed20d744256ee2d9aa6ec1a633d0/Screenshot_from_2023-01-03_23-53-53.png)

![Server Side](uploads/f75653a2f03ab6cd68977340f85d5baa/Screenshot_from_2023-01-03_23-52-32.png)

### 5. Check Accessibility and Usability

Accessibility and usability results can be seen by clicking the links.

[Checklist Usability](uploads/23665ac5888d9398392e4b0d31b600ef/Checklist_de_Usabilidade\_-\_SAPO_UX.pdf)

[Checklist Accessibility](uploads/e152991c65d35e3edd114ac539e92af7/Checklist_de_Acessibilidade\_-\_SAPO_UX.pdf)

### 6. HTML & CSS Validation

HTML & CSS validation can be seen by clicking the links.

#### 6.1. HTML Validation

[BannedPartial.pdf](uploads/6131149001782f67e18588d7f354b3fc/BannedPartial.pdf) \
[CommentPartial.pdf](uploads/021d5a22cf7565e4f7fafec671b1d832/CommentPartial.pdf) \
[CreateEventPage.pdf](uploads/af5e9336bf6f76a6573ba085863c1ffe/CreateEventPage.pdf) \
[InvitePartial.pdf](uploads/c697eeb4bf7682f09b3f6c1d976e0c8c/InvitePartial.pdf) \
[InvitesPartial.pdf](uploads/5acafbbb6077d4582d81ec65f627c3d5/InvitesPartial.pdf) \
[Layout.pdf](uploads/4424d02429ddcf31a3b11c476cfcf1ad/Layout.pdf) \
[OwnedPartials.pdf](uploads/282910b7bac4a43dff7c68f2b0d75c24/OwnedPartials.pdf) \
[PollPartial.pdf](uploads/1685611ef3caa98b835e0064f1959132/PollPartial.pdf) \
[ProfilePage.pdf](uploads/c694898483147099c8ea0052dcc19628/ProfilePage.pdf) \
[ProfileSettingsPartial.pdf](uploads/45459d4dc84ce57c113af4d8ece5b5c5/ProfileSettingsPartial.pdf) \
[SecuritySectionPartial.pdf](uploads/fa0be9caa83ad44184ce8f2ff71a232c/SecuritySectionPartial.pdf) \
[TicketsPartial.pdf](uploads/91b569acc7d0477efbd51fe2ac133198/TicketsPartial.pdf) \
[UserPartial.pdf](uploads/0f24dad51f363ad0d907fb4739a5efd1/UserPartial.pdf) \
[EditProfilePage.pdf](uploads/48567502070f755a40e26b2c20e696d0/EditProfilePage.pdf) \
[EventPage.pdf](uploads/abe61fda84149e7d2541ae6c0735472a/EventPage.pdf) \
[EventPartial.pdf](uploads/a09b60ed78f24833c575b331b012f95a/EventPartial.pdf) \
[EventParticipantsPage.pdf](uploads/16b442a96a4575baa032d92fd2c9f891/EventParticipantsPage.pdf) \
[Events.pdf](uploads/d99abdd2c55a2a27dde4bbf37dddbf1f/Events.pdf) \
[EventSettingsPage.pdf](uploads/3b29f59220069e3b722e64579e5eb8be/EventSettingsPage.pdf) \
[footer.pdf](uploads/d357a16ff4ddf14100a6bc0352f8355d/footer.pdf) \
[FormVote.pdf](uploads/24b09a9e70866fa72ae127e8aa2133aa/FormVote.pdf) \
[header.pdf](uploads/af3c807f1da0c6651d01450cce3978a6/header.pdf) \
[HomePage.pdf](uploads/a7c72165a96ce4ea4d8085dc57d7d6cd/HomePage.pdf)

#### 6.2. CSS Validation

[BannedCSS.pdf](uploads/bacc5a803f845e5357b68b21bc873814/BannedCSS.pdf) \
[MainCSS.pdf](uploads/a9a741e29e7dbee721b3e0858c3e6a51/MainCSS.pdf) \
[StaticPageCSS.pdf](uploads/3742fcc2b8b6f1d99e72f4d7e6e0aa35/StaticPageCSS.pdf) \
[EventCSS.pdf](uploads/18f7d95f79116b4371299f59edf77d67/EventCSS.pdf)

### 7. Revisions to the Project

As we were implementing the project there were requirements that no longer fit our logic or ended up beign adapted to the site logic. The database was also changed to fit the new requirements, as well renaming to laravel conventions and adding new tables.

### 8. Web Resources Specification

> Updated OpenAPI specification in YAML format to describe the final product's web resources.

> Link to the `a9_openapi.yaml` file in the group's repository.

```yaml
openapi: '3.0.2'
info:
  title: LBAW Eventeur Web API
  version: '1.0'
  description: 'Web Resources Specification (A7) Eventeur'

servers:
  - url: https://api.server.test/v1
    description: Production server

tags:
  - name: 'M01: Authentication and Profile'
  - name: 'M02: Events'
  - name: 'M03: Users'
  - name: 'M04: Administration'
  - name: "M05: Static Pages"
  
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
         description: 'Ok. Show [UI11: Sign in](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/5b9a4b8a8a29cd50714517b2f9fb3f8e/login.png)'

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
               username:          
                 type: string
               password:    
                 type: string
             required:
                  - username
                  - password
      responses:
        '302':
          description: 'Redirect after processing the login credentials.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to [UI02: Homepage Authenticated user](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/8d65ae9b518826f462eabc60eeec63a2/homepage_auth.png).'
                  value: '/users/{id}'
                302Error:
                  description: 'Failed authentication. Redirect to [UI11: Sign in](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/5b9a4b8a8a29cd50714517b2f9fb3f8e/login.png).'
                  value: '/login'

  /logout:
   post:
     operationId: R103
     summary: 'R103: Logout Action'
     description: 'Logout the current authenticated user. Access: USR, ADM'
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
                 description: 'Successful logout. Redirect to[UI11: Sign in](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/5b9a4b8a8a29cd50714517b2f9fb3f8e/login.png).'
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
          description: 'Ok. Show [UI12: Sign up](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/2da94ebbbad5e5d11b72c8c81366eee2/signup.png).'

    post:
      operationId: R105
      summary: 'R105: Register Action'
      description: 'Processes the new user registration form submission. Access: PUB'
      tags:
       - 'M01: Authentication and Profile'
    
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                password: 
                  type: string
                confirmPassword:
                  type: string
              required:
                - name
                - email
                - password
                - confirmPassword
      
      responses:
       '302':
         description: 'Redirect after processing the new user information.'
         headers:
           Location:
             schema:
               type: string
             examples:
               302Success:
                 description: 'Successful authentication. Redirect to [UI02: Homepage Authenticated User](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/ce8004f0e65cfe58c0246c864cb66ecf/profile.png).'
                 value: '/users/{id}'
               302Failure:
                 description: 'Failed authentication. Redirect to [UI11: Sign in](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/5b9a4b8a8a29cd50714517b2f9fb3f8e/login.png).'
                 value: '/register'

  
  /profile/{id}:
    get:
      operationId: R106
      summary: 'R106: View user profile'
      description: 'Show the individual user profile. Access: USR'
      tags:
        - 'M01: Authentication and Profile'

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '200':
          description: 'Ok. Show [UI31: User Profile](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/ce8004f0e65cfe58c0246c864cb66ecf/profile.png)'


  /profile/{id}/edit:
    get:
      operationId: R107
      summary: "R107: Edit user profile"
      description: "Provide a form with the user's data to be edited. Access: USR"
      tags:
        - "M01: Authentication and Profile"
      responses:
        "200":
          description: "Ok. Redirect to [UI32: User Settings Profile](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/90a1077b0d62a7ed3dc6e3448dff3a3f/setprof.png)."
    
    post:
        operationId: R108
        summary: "R108: Edit user profile"
        description: "Processes the form information to update user information. Acess: USR"
        tags:
          - "M01: Authentication and Profile"
        requestBody:
          required: true
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  image:
                    type: string
                    format: binary
                  name:
                    type: string
                  description:
                    type: integer
                  oldPassword:
                    type: string
                  newPassword:
                    type: string
                  confirmPassword:
                    type: string
                  email:
                    type: string
                    format: email
                  confirmEmail:
                    type: string
                  
        responses:
          "302":
            description: 'Redirect after processing new account settings.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: "Account settings saved. Redirect to [UI31: User Profile](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/ce8004f0e65cfe58c0246c864cb66ecf/profile.png)."
                    value: "/profile/{id}"
                  302Failure:
                    description: "Couldn't save settings. Redirect to [UI32: User Settings Profile](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/90a1077b0d62a7ed3dc6e3448dff3a3f/setprof.png)."
                    value: "/profile/profile_settings"

  /profile/{id}/{invite_id}/accept_invitation:
    get:
      operationId: R109
      summary: "R109: Accept Invitation."
      description: "Accept invitation sent by an event manager. Access: USR"
      tags:
        - 'M01: Authentication and Profile'
      parameters:
        - name: id
          in: path
          schema:
            type: integer
          required: true
        - name: invite_id
          in: path
          schema:
            type: integer
          required: true
        
      responses:
        "200":
          description: "Ok. Show [UI31: User Profile](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/ce8004f0e65cfe58c0246c864cb66ecf/profile.png)."
  
  
  /profile/{id}/{invite_id}/ignore_invitation:
    get:
      operationId: R110
      summary: "R110: Ignore Invitation."
      description: "Ignore invitation sent by an event manager. Access: USR"
      tags:
        - 'M01: Authentication and Profile'
      parameters:
        - name: id
          in: path
          schema:
            type: integer
          required: true
        - name: invite_id
          in: path
          schema:
            type: integer
          required: true

      responses:
        "200":
          description: "Ok. Show [UI31: User Profile](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/ce8004f0e65cfe58c0246c864cb66ecf/profile.png)."

  /profile/{id}/delete:
    post:
      operationId: R111
      summary: "R111: Delete Account."
      description: "Delete Your Account. Access: USR."
      tags:
        - 'M01: Authentication and Profile'
      responses:
        "302":
          description: 'Redirect to home page after deleting account.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Account deleted. Redirect to home page."
                  value: "/"
                302Failure:
                  description: "Couldn't delete the account. Redirect to security page."
                  value: "/profile/{id}/edit"

  /forgot-password:
    post:
      operationId: R112
      summary: "R112: Reset Password."
      description: "Reset your password. Access: PUB."
      tags:
        - "M01: Authentication and Profile"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
              required:
                - email
    
      responses:
        "302":
          description: "Redirect after processing new password."
          headers:
            Location:
              schema:
                type: string
              example:
                302Success:
                  description: "Password recovering successfully. Redirect to login page."
                  value: "/login"
                302Failure:
                  description: "Password could't recovery. Redirect to recovery password page."
                  value: ""

  # M02: Events
  
  /:
    get:
      operationId: R201
      summary: "R201: View events in homepage."
      description: "Get events display on the homepage. Acess: PUB."
      tags:
        - "M02: Events."
      responses:
        "200":
          description: "Ok. Show homepage with events."
  
  /event/{id}:
    get:
      operationId: R202
      summary: "R202: View event."
      description: "Get the page of an event. Access: PUB."
      tags:
        - "M02: Events."
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
        
      responses:
        "200":
          description: "Ok. Show [UI21: Event](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/87338724ad3f9faaa79c7cdadc14df96/event.png)."

  /search:
    get:
      operationId: R203
      summary: "R203: Search events."
      description: "Searches for events using keywords and filters. Access: PUB."
      tags:
        - "M02: Events."
 
      parameters:
        - in: query
          name: query
          description: "String to user for full-text or exact match search."
          schema:
            type: string
          required: false
        - in: query
          name: tags
          description: "Tags to serach for"
          schema: 
            type: string
          required: false
      
      responses:
        "200":
          description: "Success"
          content:
            application/json:
              schema:
                type: array
                items: 
                  type: object
                properties:
                  id:
                    type: integer
                  name:
                    type: string
                  start_date:
                    type: string
                    format: date
                  end_date:
                    type: string
                    format: date
                  num_tickets:
                    type: integer
                  description:
                    type: string
                  privacy:
                    type: string
                    enum:
                      - public
                      - private

  /vote:
    post:
      operationId: R204
      summary: "R204: Vote for an event that you have access. Access USR."
      description: "Upvote an event."
      tags:
        - "M02: Events."
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '200':
          description: OK
        default:
          description: Unexpected error


  /event/{id}/delete_event:
    post:
      operationId: R205
      summary: "R205: Cancel an event."
      description: "Set event as cancel and delete it. Access OWR."
      tags:
        - "M02: Events"
      responses:
        "302":
          description: "Redirect after deletion of event."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Event deleted with success. Redirect to [UI02: Homepage Authenticated user](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/ad6bfb93c25979ce4271c6f0577b215c/createvent.png)."
                  value: "/profile/{id}/created_events"
                302Failure:
                  description: "Couldn't delete the event. Redirect to [UI21: Event](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/87338724ad3f9faaa79c7cdadc14df96/event.png)."
                  value: "/event/{id}"


  /event/{id}/event_settings:
    get:
      operationId: R206
      summary: 'R206: Edit Event Form'
      description: 'Provide a form to edit the event. Access: OWR'
      tags:
       - "M02: Events"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
       '200':
         description: 'Ok. Show edit event form.'
    
    post:
      operationId: R207
      summary: "R207: Edit Event Action"
      description: "Process information give to change information about the event. Access OWR"
      tags:
        - "M02: Events"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                tags:
                  type: array
                description:
                  type: string
                image:
                  type: string
                  format: binary
                  
      responses:
        "302":
          description: "Redirect after edition."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Event edited with success. Redirect [UI21: Event](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/87338724ad3f9faaa79c7cdadc14df96/event.png)."
                  value: "/event/{id}"
                302Failure:
                  description: "Couldn't edit the event. Redirect event edit form."
                  value: "/event/{id}/event_settings"
      

  /event/{id}/event_participants:
    get:
      operationId: R208
      summary: "R208: Manage Event Attendees"
      description: "Show the event participants of the event. Access: USR"
      tags: 
        - "M02: Events"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        "200":
          description: "OK. Show page with event attendes."


  /create_event:
    get:
      operationId: R209
      summary: "R209: Create event form"
      description: "Provide a create event form. Access USR."
      tags:
        - "M02: events"
      responses:
        "200":
          description: "OK. Show [UI22: Create Event](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/ad6bfb93c25979ce4271c6f0577b215c/createvent.png)."

    post:
      operationId: R210
      summary: "R210. Create an event."
      tags:
        - "M02: Events"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                description:
                  type: string
                start_date:
                  type: string
                  format: date
                  example: "2022-10-29"
                end_date:
                  type: string
                  format: date
                  example: "2022-10-31"
                capacity:
                  type: integer
                privacy:
                  type: string
                  enum:
                    - public
                    - private
                num_tickets:
                  type: integer
                price:
                  type: integer
                image:
                  type: string
                  format: binary
              required:
                - name
                - description
                - start_date
                - end_start
                - capacity
                - privacy
                - num_tickets
                - price
      
      responses:
        "302":
          description: "Redirect after processing the new user information."
          headers:
            Location:
              schema:
                type: string
              example:
                302Success:
                  description: "Successful event creation. Redirect to [UI31: User Profile](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/ce8004f0e65cfe58c0246c864cb66ecf/profile.png)."
                  value: "/users/{id}"
                302Failure:
                  description: "Event creation failed. Redirect to [UI22: Create Event](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/ad6bfb93c25979ce4271c6f0577b215c/createvent.png)."
                  value: "/create_event"    

  /event/{id}/create_poll:
    post:
      operationId: R211
      summary: "R211: Create a poll."
      description: "Create a poll in a event. Access: OWN"
      tags:
        - "M02: Events"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                question:
                  type: string
                option1:
                  type: string
                option2:
                  type: string
                option3:
                  type: string
                option4:
                  type: string
                option5:
                  type: string
                option6:
                  type: string
              required:
                - "question"
                - "question1"
                - "question2"

      responses:
        "302":
          description: "Redirect after processing the new poll."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Poll created successfully. Redirect to event page."
                  value: "/event/{id}"
                302Failure:
                  description: "Poll couldn't be created. Redirect to event page."
                  value: "/event/{id}"

  /event/{id}/answer_poll:
    post:
      operationId: R212
      summary: "R212: Answer a poll."
      description: "Provide a way to answer a poll. Access: USR."
      tags:
        - "M02: Events"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                option:
                  type: string
              required:
              - option
      
      responses:
        "302":
          description: "Redirect after processing the new vote."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Poll answered successfully. Redirect to the event page."
                  value: "/event/{id}"
                302Failure:
                  description: "Couldn't answered the poll. Redirect to the event page."
                  value: "/event/{id}"

  /api/comment:
    post:
      operationId: R213
      summary: "R213: Create a comment."
      description: "Create a comment in a event. Access: USR."
      tags:
        - "M02: Events"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                content:
                  type: string

      responses:
        "302":
          description: "Redirect after commenting."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Comment posted successfuly. Redirect to event page."
                  value: "/event/{id}"
                302Failure:
                  description: "Couldn't post comment successfuly. Redirect to event page."
                  value: "/event/{id}"
  
  /api/comment/delete:
   post:
      operationId: R214
      summary: "R214: Delete comment"
      description: "Deletes the comment."
      tags:
        - "M02: Events"
      responses:
        '200':
          description: OK
        default:
          description: Unexpected error
  

  # M03: Users

  /api/invite:
    post:
      operationId: R301
      summary: "R301: Invite a person."
      description: "Invite a person to participate in an event. Access: OWR."
      tags:
        - "M03: Users"
      responses:
        "302":
          description: "Redirect after sent invite."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Invite sent successfuly. Redirect to event page."
                  value: "/event/{id}"
                302Failure:
                  description: "Couldn't send invite. Redirect to event page."
                  value: "/event/{id}"

  /api/give_ticket:
    post:
      operationId: R302
      summary: "R302: Give a ticket to a user to ba able to attend to your event."
      description: "Give ticket to a user. Access: OWR."
      tags: 
        - "M03: Users"
      responses:
        '200':
          description: Ok
        default:
          description: Unexpected error


  /api/invite/delete:
    delete:
      operationId: R303
      summary: "R304: Cancel Invitation Action."
      description: "Cancel Invitation sent by a event manager. Access: OWR"
      tags:
        - "M03: Users"
      responses:
        '200':
          description: OK
        default:
          description: Unexpected error


  /api/give_ticket/delete:
    post:
      operationId: R305
      summary: "R305: Cancel a ticket."
      description: "Cancel a ticket that was sent to a user. Access OWR."
      tags:
        - "M03: Users"
      responses:
        "302":
          description: "Redirect after cancelation."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Event deleted with success. Redirect to management participations page."
                  value: /event/{id}/event_participants
                302Failure:
                  description: "Event deleted with success. Redirect to management participations page."
                  value: /event/{id}/event_participants

  /api/request_join:
     post:
      operationId: R305
      summary: "R306: Request to join an event."
      description: "Request to join an event created by a event owner. Access USR."
      tags:
        - "M03: Users"
      responses:
        '200':
          description: OK
        default:
          description: Unexpected error
  

  /api/markAsRead/{notification_id}:
    post:
      operationId: R306
      summary: "R306: Mark notificaiton as read."
      description: "Mark notificaiton as read. Access OWR."
      tags:
        - "M03: Users"
      responses:
        '200':
          description: OK
        default:
          description: Unexpected error
        
  # M04: Administration

  /admin:
    get:
      operationId: R401
      summary: "R401: View Admin dashboard."
      description: "Display admin dashboard. Access: ADM."
      tags: 
        - "M04: Administration"
      responses:
        "200":
          description: "OK. Show dashboard page."

  /admin/users:
    get:
      operationId: R402
      summary: "R402: View users."
      description: "Display users for the admin. Access: ADM"
      tags: 
        - "M04: Administration"
      responses:
        "200":
          description: "OK. Show page with users."
  
  /admin/users/{id}:
    get:
      operationId: R403
      summary: "R403: View a specific user."
      description: "See a user profile. "
      tags: 
        - "M04: Administration"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "OK. Show page with users."

  /admin/users/{id}/edit:
    get:
      operationId: R404
      summary: "R404: Get a form to edit user profile."
      description: "Get user profile. Access: ADM"
      tags: 
        - "M04: Administration"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "OK. Show page with users."

    put:
      operationId: R405
      summary: "R405: Edit user profile."
      description: "Process the form information to edit the profile of a user. Access: ADM"
      tags:
        - "M04: Administration"

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                description:
                  type: string
                image:
                  type: string
                  format: binary
      responses:
        "302":
          description: "Redirect after processing user profile edition."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Profile changes saved. Redirect to user profile page."
                  value: /admin/users/{id}
                302Failure: 
                  description: "Couldn't dave settings. Redirect to settings page."
                  value: /admin/users/{id}/edit


  /admin/users/{id}/delete:
    delete:
      operationId: R406
      summary: "R406: Delete user account."
      description: "Remove user from the system."
      tags:
        - "M04: Administration"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '200':
          description: OK
        default:
          description: Unexpected error

  /admin/create:
    get:
      operationId: R407
      summary: "R407: Get create admin account form."
      description: "Get form to create a new admin."
      tags:
        - "M04: AAdministration"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "Ok. Show admin creation account form."
    
    post:
      operationId: R408
      summary: "R408: Create admin account"
      description: "Processes the form information to create a new admin. Access: ADM"
      tags:
        - "M04: Administration"

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                password:
                  type: string
                admin:
                  type: boolean
              required:
                - name
                - password
                - admin

      responses:
        "302":
          description: 'Redirect after processing the account information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Admin account create. Redirect to admin dashboard page."
                  value: "/admin"
                302Failure:
                  description: "Couldn't create admin account. Redirect to creation admin acount page."
                  value: "/admin/create"
  
  /admin/users/{id}/ban:
    post:
      operationId: R408
      summary: "R408: Ban User"
      description: "Ban users with bad behaviour. Access: ADM"
      tags:
        - "M04: Administration"
      requestBody:
        required: true
        content: 
          application/x-www-form-urlencoded:
            schema: 
              type: object
              properties:
                reason:
                  type: string
              required:
                - reason

      responses:
        "302":
          description: "Redirect after processing"
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Ban successfully."
                  value: "/admin/users/{id}/ban"
                302Failure:
                  description: "Couldn't ban user."
                  value: "/admin/users/{id}/ban"

  /admin/users/{id}/unban:
    post:
      operationId: R409
      summary: "R409: Unban"
      description: "Unban a user. Access: ADM"
      tags:
        - "M04: Administration"
      responses:
        "200":
          description: "Ok. User unban."

  /admin/event/{id}:
    get:
      operationId: R409
      summary: "R409: See event."
      description: "Display event. Access: ADM."
      tags:
        - "M04: Administration"
      responses:
        "200":
          description: "OK. Show page of an event."
  
  /admin/events:
    get:
      operationId: R410
      summary: "R410: See events."
      description: "Display events. Access: ADM."
      tags:
        - "M04: Administration"
      responses:
        "200":
          description: "OK. Show pages with events."

  /admin/events/{id}/edit:
    get:
      operationId: R404
      summary: "R404: Get a form to edit event profile."
      description: "Get event profile. Access: ADM"
      tags: 
        - "M04: Administration"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "OK. Show page with users."

    put:
      operationId: R405
      summary: "R405: Edit event."
      description: "Process the form information to edit the event. Access: ADM"
      tags:
        - "M04: Administration"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                description:
                  type: string
                image:
                  type: string
                  format: binary
      responses:
        "302":
          description: "Redirect after processing user profile edition."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Profile changes saved. Redirect to event profile page."
                  value: /events/{id}
                302Failure: 
                  description: "Couldn't dave settings. Redirect to settings page."
                  value: /events/{id}/edit
  
  /admin/events/{id}/delete:
    delete:
      operationId: R406
      summary: "R406: Delete event."
      description: "Remove event from the system. Access: OWR."
      tags:
        - "M04: Administration"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '200':
          description: OK
        default:
          description: Unexpected error
  
  
  

  # Static Pages  
  /about:
    get:
      operationId: R504
      summary: "R504: Display about page"
      description: "Display about page. Access: PUB"
      tags:
        - "M05: Static Pages"
      responses:
        "200":
          description: "Ok. Show [UI51: About](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/bbe325c81b38fa66bfc5aefa5519edb1/about.png)."

  /faq:
    get:
      operationId: R502
      summary: "R502: Display faq page"
      description: "Display help page. Access: PUB"
      tags:
        - "M05: Static Pages"
      responses:
        "200":
          description: "Ok. Show [UI52: FAQs](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/e2914cb42eba85596b1f118ab07ac026/faqs.png)."

  /contact:
    get:
      operationId: R505
      summary: "R505: Display contacts page."
      description: "Display contacts page. Access: PUB"
      tags:
        - "M05: Static Pages"
      responses:
        "200":
          description: "Ok. Show [UI53: Contacts](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/1f92f5d7788448f032927bd2bb4e899f/contacts.png)."
    
    post:
      operationId: R506
      summary: "R506: Process information used in the contacts page."
      tags:
        - "M05: Static Pages"

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                subject:
                  type: string
                content:
                  type: string
              required:
                - name
                - email
                - content

      responses:
        "302":
          description: 'Redirect after processing the contanct us information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Information sent. Redirect to [UI02: Homepage Authenticated user](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/8d65ae9b518826f462eabc60eeec63a2/homepage_auth.png)."
                  value: "/"
                302Failure:
                  description: "Couldn't sent information. Redirect [UI53: Contacts](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/wikis/uploads/1f92f5d7788448f032927bd2bb4e899f/contacts.png)."
                  value: "/contact"  
```

### 9. Implementation Details

#### 9.1. Libraries Used

Frameworks:

* [Laravel](https://laravel.com): a PHP Framework For Web Artisans.

Framework package:

* [Socialite](https://laravel.com/docs/9.x/socialite): a Laravel wrapper around OAuth 1 & OAuth 2 libraries. Used to authenticate users using google on the [OAuthController](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/blob/main/app/Http/Controllers/OAuthController.php).

Libraries:

* [Bootstrap](http://getbootstrap.com): an open source toolkit for developing with HTML, CSS, and JS.
* [Font Awesome](https://fontawesome.com): icon set and toolkit.

Services:

* [Email](https://laravel.com/docs/9.x/mail): a service to send emails. Used to send emails to users when reset their [password](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2224/-/blob/main/app/Http/Controllers/PasswordController.php).

#### 9.2 User Stories

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
| US101 | See Home Page | M05: Static Pages | High | Bernardo Ferreira | 100% |
| US102 | See FAQ Page | M05: Static Pages | High | João Pinheiro, Bernardo Ferreira | 100% |
| US103 | See About Page | M05: Static Pages | High | João Pinheiro | 100% |
| US104 | See Contact Page | M05: Static Pages | High | João Pinheiro | 100% |
| US105 | Search events | M02: Events | High | João Pinheiro | 100% |
| US106 | Browse events | M02: Events | High | Bernardo Ferreira | 100% |
| US107 | View event | M02: Events | High | João Pinheiro | 100% |
| US201 | Sign-in | M01: Authentication and Profile | High | Bernardo Ferreira | 100% |
| US202 | Sign-up | M01: Authentication and Profile | High | Bernardo Ferreira | 100% |
| US301 | Sign-out | M01: Authentication and Profile | High | Bernardo Ferreira | 100% |
| US302 | See Profiles | M01: Authentication and Profile | High | João Pinheiro, Bernardo Ferreira | 100% |
| US303 | Edit Profile | M01: Authentication and Profile | High | João Pinheiro, Bernardo Ferreira | 100% |
| US305 | See attending events | M03: Users | High | Bernardo Ferreira | 100% |
| US306 | Create event | M02: Events | High | Bernardo Ferreira | 100% |
| US307 | Invite to event | M03: Users | High | João Pinheiro, Telmo Botelho | 100% |
| US313 | Manage Invites received | M03: Users | High | Bernardo Ferreira | 100% |
| US403 | Upvote a event/comment | M02: Events | High | João Pinheiro | 100% |
| US404 | View event comments | M02: Events | High | João Pinheiro | 100% |
| US501 | Give ticket to event | M03: Users | High | João Pinheiro | 100% |
| US502 | Update event | M02: Events | High | João Pinheiro, Bernardo Ferreira | 100% |
| US503 | Manage event attendees | M02: Events | High | João Pinheiro, Telmo Botelho | 100% |
| US505 | Cancel event | M02: Events | High | João Pinheiro, Bernardo Ferreira | 100% |
| US508 | Manage Invites sent to event | M02: Events | High | João Pinheiro | 100% |
| US509 | Manage requests to join event | M02: Events | High | João Rodrigo | 100% |
| US601 | Delete user | M04: Administration | High | João Pinheiro | 100% |
| US602 | Edit user | M04: Administration | High | João Pinheiro | 100% |
| US603 | Browse users | M04: Administration | High | João Pinheiro | 100% |
| US605 | View event details | M04: Administration | High | Bernardo Ferreira | 100% |
| US606 | Browse events | M04: Administration | High | Bernardo Ferreira | 100% |
| US607 | Edit event detials | M04: Administration | High | Bernardo Ferreira | 100% |
| US608 | Delete event | M04: Administration | High | Bernardo Ferreira | 100% |
| US108 | Search by tag | M02: Events | Medium | Bernardo Ferreira | 100% |
| US203 | Sign-in with OAuth API | M01: Authentication and Profile | Low | João Pinheiro | 100% |
| US204 | Sign-up with OAuth API | M01: Authentication and Profile | Low | João Pinheiro | 100% |
| US304 | Delete Account | M01: Authentication and Profile | Medium | Bernardo Ferreira | 100% |
| US308 | Request to join event | M03: Users | Medium | João Pinheiro, João Rodrigo | 100% |
| US309 | Notifications | M03: Users | Medium | João Pinheiro, Telmo Botelho | 100% |
| US311 | Recover password | M01: Authentication and Profile | Low | João Pinheiro | 100% |
| US401 | Comment on event | M02: Events | Medium | João Pinheiro | 100% |
| US404 | View attendees on event | M02: Events | Medium | João Pinheiro | 100% |
| US406 | Leave event | M02: Events | Medium | Bernardo Ferreira | 100% |
| US408 | Delete comment | M02: Events | Medium | João Pinheiro | 100% |
| US409 | Answer Polls | M02: Events | Medium | Bernardo Ferreira | 100% |
| US504 | Visibility of events | M02: Events | Medium | João Pinheiro | 100% |
| US506 | Create Polls | M02: Events | Medium | Bernardo Ferreira | 100% |
| US312 | Appeal for unblock | M01: Authentication and Profile | Low | João Pinheiro | 100% |
| US109 | Exact Match Search | M02: Events | High | João Rodrigo | 100% |
| US110 | Full-text Search | M02: Events | High | João Rodrigo | 100% |
| US111 | Search over Multiple Attributes | M02: Events | Medium | João Pinheiro | 100% |
| US112 | Search Filters | M02: Events | Medium | João Pinheiro | 100% |
| US113 | Order results | M02: Events | Low | João Pinheiro | 100% |

---

## A10: Presentation

### 1. Product presentation

This project intends to specify, develop, and promote a system available through the web for the management of events. Our event website allows users to easily create and manage events, as well as request tickets for those events. Features include event creation and customization, and event management tools for organizers. Attendees can browse their events on their personal calendars and receive notifications.

URL to the product: http://lbaw2224.lbaw.fe.up.pt

URL to the pdf presentation:

### 2. Video presentation

URL to the video presentation: [Video](https://drive.google.com/file/d/1ofKciXhaPcdSL0GzfSd_nb8qqEUIjjiV/view?usp=sharing)

![Foto do vídeo](uploads/a6945ec7466c1b493f2b8b9667a5fd78/Captura_de_ecrã_2023-01-03_225324.png)

---

## Revision history

---

GROUP2224, 03/01/2022

* Bernardo António Magalhães Ferreira, up201806581@fe.up.pt(Editor)
* João de Oliveira Gigante Pinheiro, up202008133@fe.up.pt
* João Luís Cardoso Rodrigo, up201705110@fe.up.pt
* Telmo Costa Botelho, up201806821@fe.up.pt