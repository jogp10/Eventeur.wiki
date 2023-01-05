# ER: Requirements Specification Component

Eventeur is the newest web platform for event management, helping users create and schedule events in a practical and simple way. With this tool, you will never miss an event again.

## A1: Eventeur

The main goal of Eventeur is to develop a web-based event management platform where you can create, organize and manage events. From simple events, such as birthday parties, to more complex ones, such as big concerts. All of that can be planned using this very intuitive website. 

This platform will allow people to create public and private events. To join a private event you must receive an invitation from its creator or ask to join, however, to join a public one you can search for it and join if you'd like. To search for events you can use tags or keywords. Users can only see private event information once they accept the invite that they recieved. In addition, you can create your own events and invite everyone that you'd like. 

Our application will have three types of authenticated users, administrator, event attendee, and event manager. The administrator will have permission to customize the event page, manage participants, manage users, give permissions, create pools and cancel events. The event attendee user will have permission to view the event description, abandon it, interact with other users in the event's feed and invite other users (if the event is public). Finally, an event manager will have all the attendee permissions plus the ability to invite other users (for private events) and create pools.

The last type of user is visitor. These users need to be registered in our application and authenticated to be able to have access to events. This type of user can only search and see the events and their associated posts, but they can't participate in them.

---

## A2: Actors and User stories

This artifact contains the specification of the actors and their user stories.

### 1. Actors

For the Eventeur system, the actors are represented in the following Figure and described in the Table.

![eventeur actors](uploads/08638b8e348a293f841e7e4ab6c2f2a7/image.png "Figure 1: Actors")

Figure 1: Actors
| Identifier | Description |
|------------|-------------|
| User | Generic user that has access to public information |
| Visitor | Unauthenticated user that can sign-in or sign-up |
| Authenticated User | Authenticated user, that has access to public events and private events he is a part of |
| Event Attendee | Authenticated user that can buy tickets and has access to all event interactions |
| Event Manager | Authenticated user that can create events, invite other users to his events, or sell tickets to other users |
| Administrator | Authenticated user that is responsible for the management of users (authentication and reports) and events (reports). |
| OAuth API | External OAuth API that can be used to register or authenticate into the system |

Table 1: Actor's description

### 2. User Stories

#### 2.1. User
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US101 | See Home Page | High | As a User, I want to see my home page, so that I can start to interact with the system. |
| US102 | See FAQ | High | As a User, I want to be able to access a page where there are frequently asked questions answered so that I can rapidly solve a common problem |
| US103 | Consult About | High | As a User, I want to be able to consult a page where I can learn about the app's history, and guidelines |
| US104 | Consult Contacts | High | As a User, I want to be able to consult a page where the contacts are described, so that I can contact the administrators if needed |
| US105 | Search | High | As a User, I want to be able to search by keywords or tags (#) using the search bar, so that I can browse events with a specific topic |
| US106 | Browse | High | As a User, I want to be able to browse through the public events available, so that I can see what events are available without any filtering |
| US107 | View | High | As a User, I want to be able to view the page of an event, so that I can see that event information. |
| US108 | Explore by Tag | Medium | As a User, I want to be able to explore events by tag, so that I can see all events with a specific tag. |

Table 2: User's user stories

#### 2.2. Visitor
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US201 | Sign-in | High | As a Visitor, I want to sign into the system using a pre-existing account |
| US202 | Sign-up | High | As a Visitor, I want to create an account to use in the system |
| US203 | Sign-in with OAuth API | Low | As a Visitor, I want to sign into the system using a pre-existing account linked to my Google account |
| US204 | Sign-up with OAuth API | Low | As a Visitor, I want to create an account to use in the system using my Google account |

Table 3: Visitor's user stories

#### 2.3. Authenticated User
| Identifier | Name | Priority | Description |
|:----|:----|:----|:----|
| US301 |Log out|High|As an Authenticated User, I want to log out of my session, so I can share the same device with other users|
| US302 |See Profiles|High|As an Authenticated User, I want to see users' profiles, so I can see more details about them|
| US303 |Edit Account|High|As an Authenticated User, I want to edit my account, so I can update my details|
| US304 |Delete Account|High|As an Authenticated User, I want to delete my account, so I no longer share my information with the platform|
| US305 |See events|High|As an Authenticated User, I want to see the events I'm attending, so I can attend them|
| US306 |Create|High|As an Authenticate user, I want to be able to create an event, so I can become an event manager|
| US307 |Invite|High|As an Authenticated User, I want to be able to invite other users to an event, so that I can share the event with them|
| US308 |Request|Medium|As an Authenticate user, I want to be able to request to join a public event, so that I can attend it.|
| US309 |Notifications|Medium| As an Authenticate user, I want to be able to receive notifications, so that I can easily see new updates.| 
| US310 |Buy Ticket|Low|As an Authenticate user, I want to be able to buy a ticket to a paid event, so that I can attend an event|
| US311 |Recover Password|Low|As an Authenticated User, I want to recover my password, so that I am not locked out of my account|
| US312 |Manage Invitations Sent|Low|As an Authenticated User, I want to be able to manage the invitations I sent, so that I can cancel them if needed|
| US313 |Manage Invitations Received|Low|As an Authenticated User, I want to be able to manage the invitations I received, so that I can accept or decline them|

Table 4: Authenticated user's user stories

#### 2.4. Event Attendee
| Identifier | Name | Priority | Description |
|:----|:----|:----|:----|
|US401|Comment|High|As an Event Attendee, I want to be able to comment on an event, so that I can interact with that event|
|US402|Upload|High|As an Event Attendee, I want to be able to upload files to the comments of that event, so that I can complement my comments|
|US403|Vote|High|As an Event Attendee, I want to be able to vote in the comments, so that I can help with some of the decisions|
|US404|View List|High|As an Event Attendee, I want to be able to see what other users are going to be attending the same event as me|
|US405|View Messages|High|As an Event Attendee, I want to be able to view the event messages, so that I can keep up with an event|
|US406|Leave|High|As an Event Attendee, I want to be able to leave an event, so that I can decide to not participate in an event anymore|
|US407|Edit Comment|High|As an Event Attendee, I want to be able to edit my comments.|
|US408|Delete Comment|High|As an Event Attendee, I want to be able to delete my comments.|
|US409|Answer Polls|Medium|As an Event Attendee, I want to answer the polls made in an event I am attending, so that I can help with some of the decisions|
|US410|Report Event|Low|As an Event Attendee, I want to be able to report an event to the administrators, so that I can complain about events I think are going against the web app's policies|


Table 5: Event Attendee's user stories

#### 2.5. Event Manager
| Identifier | Name | Priority | Description |
|:----|:----|:----|:----|
|US501|Give Ticket|High|As an Event Manager, I want to be able to give tickets to other users, so that they can attend.|
|US502|Edit|High|As an Event Manager, I want to be able to edit the details of the events I have created, so that I can change the details of an event|
|US503|Manage Event Attendees|High|As an Event Manager, I want to be able to manage the attendees of an event, so that I can accept or decline their requests to join the event|
|US504|Visibility|High|As an Event Manager, I want to be able to edit my event’s visibility, so that I can decide if it's a public or a private event|
|US505|Cancel|Medium|As an Event Manager, I want to be able to cancel the event I have created, so that I can delete an event that is no longer going to take place|
|US506|Create Poll|Medium|As an Event Manager, I want to be able to create polls for the attendees to answer, so that I can get feedback from attendees on some of the decisions|
|US507|Sell Ticket|Low|As an Event Manager, I want to be able to sell tickets to my event, so that I can make money.|
|US508|Manage Invitations Sent|Low|As an Event Manager, I want to be able to manage the invitations I sent, so that I can cancel them if needed|

Table 6: Event Manager's user stories

#### 2.6. Administrator
| Identifier | Name | Priority | Description |
|:----|:----|:----|:----|
|US601|Ban User|High|As an Administrator, I want to be able to ban users, so that I can make sure the users using the platform are following the guidelines|
|US602|View|High|As an Administrator, I want to be able to view an event’s details, so that I can make sure the event is following the guidelines|
|US603|Browse|High|As an Administrator, I want to be able to browse all the events, so that I can make sure every event is following the guidelines|
|US604|Manage Report|Medium|As an Administrator, I want to be able to see and act on reports, so that I can make sure the event is following the guidelines|
|US605|Remove Event|Medium|As an Administrator, I want to be able to remove events that have been reported, so I can make sure all the events available follow the guidelines.|

Table 7: Administrator's user stories

### 3. Supplementary Requirements

This section contains business rules, technical requirements, and other non-functional requirements for the project.

#### 3.1. Business rules

A business rule defines or constrains one aspect of the business, with the intention of asserting business structure or influencing business behaviour. Business rules often supplement usage or user interface requirements.
| ID | Name | Description |
|----|------|-------------|
| BR01 | Private events | When an event is set as private, it is not shown in search results |
| BR02 | Administrator privileges | When an administrator is logged in, it is an independent account |
| BR03 | Deleted User | When a user deletes his account, his actions will be associated to an anonymous user |
| BR04 | Deadline | The deadline for an active event must be greater than the creation date of the event |
| BR05 | Reply to own comment | The user can reply to his own comment, similar to a thread system |
| BR06 | Past Events | When an event has occurred, it is saved in past events on the user's profile |

Table 8: Business rules table

#### 3.2. Technical requirements

Technical requirements are concerned with the technical aspects that the system must meet, such as performance-related issues, reliability issues, and availability issues.
| ID | Name | Description |
|----|------|-------------|
| TR01 | Availability | The system must be available 99 percent of the time in each 24-hour period |
| TR02 | Accessibility | The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the web browser they use |
| TR03 | Usability | The system should be simple and easy to use |
| TR04 | Performance | The system should have response times shorter than 2s to ensure the user's attention |
| TR05 | Web Application | The system should be implemented as a Web application with dynamic pages (HTML5, JavaScript, CSS3, and PHP) |
| TR06 | Portability | The server-side system should work across multiple platforms (Linux, macOS, etc.) |
| TR07 | Database | The PostgreSQL database management system must be used, with a version of 11 or higher |
| TR08 | Security | The system shall protect information from unauthorized access through the use of an authentication and verification system |
| TR09 | Robustness | The system must be prepared to handle and continue operating when runtime errors occur |
| TR10 | Scalability | The system must be prepared to deal with the growth in the number of users and their actions |
| TR11 | Ethics | The system must respect the ethical principles in software development (for example, personal user details, or usage data, should not be collected nor shared without full acknowledgment and authorization from its owner) |

Table 9: Technical requirements table

The most important technical requirements are:

* Accessibility: It is critical that the Eventeur system is easily accessible without any technological difficulties or physical limitations;
* Usability: The Eventeur system is designed to be used by consumers of all ages, with or without technical experience, so it needs to be simple for the user;
* Portability: The Eventeur system is destined for personal use. To make it easily available to a large user base, it should be platform-independent.

#### 3.3. Restrictions
| ID | Name | Description |
|----|------|-------------|
| C01 | Deadline | The system should be ready to be used at the end of the semester |

Table 10: Restrictions table

## A3: Information Architecture

This artifact's main goals are: to describe and identify the user requirements, and make a preview of the user interface of the app and the multiple interactions between the user and that interface.

It is divided in two subsections: an overview of the information architecture from the viewpoint of the user and a description and prioritization of the functionality and content of some screens.

### 1. Sitemap

Below is a sitemap highlighting the relationship between the website's different pages.

![sitemap.drawio__1\_](uploads/f7e70eb33a6f1c16422372a276ad1327/sitemap.drawio__1\_.png) Figure 2: Sitemap

### 2. Wireframes and Wireflows

Wireframes are used to describe layout ideas, content, and the overall page-level design. A page wireframe defines how space is allocated and how content is prioritized, including which features are available.

Wireflows are presented to represent some main interactions with the system using a sequence of interfaces and explaining how navigation is done between them.

### 2.1. Wireframes

# UI01: Homepage Unauthenticated User

![homepage_visitor](uploads/628a4f4ddeffe0ef54d4f31ffeecd0f6/homepage_visitor.png) Figure 3: Wireframe of the homepage for unauthenticated users

# UI02: Homepage Authenticated user

![homepage_auth](uploads/8d65ae9b518826f462eabc60eeec63a2/homepage_auth.png) Figure 4: Wireframe of the homepage for authenticated users

# UI11: Sign in

![login](uploads/5b9a4b8a8a29cd50714517b2f9fb3f8e/login.png) Figure 6: Wireframe of the sign-in page

# UI12: Sign up

![signup](uploads/2da94ebbbad5e5d11b72c8c81366eee2/signup.png) Figure 5: Wireframe of the signup page

# UI21: Event

![event](uploads/87338724ad3f9faaa79c7cdadc14df96/event.png) Figure 13: Wireframe of an event page

# UI22: Create Event

![createvent](uploads/ad6bfb93c25979ce4271c6f0577b215c/createvent.png) Figure 14: Wireframe of an create event page

# UI31: User Profile

![profile](uploads/ce8004f0e65cfe58c0246c864cb66ecf/profile.png) Figure 7: Wireframe of the user profile page

# UI32: User Settings Profile

![setprof](uploads/90a1077b0d62a7ed3dc6e3448dff3a3f/setprof.png) Figure 8: Wireframe of the user profile settings

# UI33: User Settings Security

![setsec](uploads/d5be3c495cd99ed5535025c8a587dfc4/setsec.png) Figure 9: Wireframe of the user security settings

# UI51: About

![about](uploads/bbe325c81b38fa66bfc5aefa5519edb1/about.png) Figure 12: Wireframe of the about page

# UI52: FAQs

![faqs](uploads/e2914cb42eba85596b1f118ab07ac026/faqs.png) Figure 10: Wireframe of the Frequently Asked Questions (FAQs) page

# UI53: Contacts

![contacts](uploads/1f92f5d7788448f032927bd2bb4e899f/contacts.png) Figure 11: Wireframe of the contact us page

### 2.2. Wireflows

![sign](uploads/67ca19c6a5860e7589c0c9772d4b676d/sign.png) Figure 15: Wireflow centred on the sign-in/up options

![visitor](uploads/c902eec2a07682b143796796ff011ab9/visitor.png) Figure 16: Wireflow centred on the unauthenticated user's options

![profile](uploads/8ba88ae94a28912df019976a2bc28c27/profile.png) Figure 17: Wireflow centred on the authenticated user profile options

![event](uploads/b03d0d40c67fa9de1b35fbff727b6b19/event.png) Figure 18: Wireflow centred on the event page options

---

## Revision history

22/09/2022 - Bernardo António Magalhães Ferreira

27/09/2022 - Telmo Costa Botelho

30/09/2022 - Telmo Costa Botelho

09/11/2022 - João de Oliveira Gigante Pinheiro

21/11/2022 - João de Oliveira Gigante Pinheiro
---

GROUP2224, 30/09/2022

* Bernardo António Magalhães Ferreira, up20180658@fe.up.pt
* Telmo Costa Botelho, up201806821@fe.up.pt (Editor)
* João Luís Cardoso Rodrigo, up201705110@up.pt
* João de Oliveira Gigante Pinheiro, up202008133@up.pt