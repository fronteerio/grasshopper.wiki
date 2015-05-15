# Multi-tenancy

Grasshopper is a multi-tenant AND multi-application project. This means that 1 running grasshopper process can support multiple organisations and multiple applications within each organisation.

For example assume that the following organisations want to use Grasshopper:
 * University of Springfield who wants
   - A timetable application
 * Hudson University who wants
   - A timetable application
   - A talks application

They can share 1 set of infrastructure who will service both universities (and many more)
In the above example, the University of Springfield and Hudson University are `Tenant`s. The timetable and talks applications are `App`s. The following diagrams shows how this looks like:
![](https://cldup.com/1011ZNnkh3.thumb.png)

Each application should have its own hostname. This means that the following URLs should all point to the same Grasshopper instance:
- timetable.springfield.edu
- timetable.hudson.edu
- talks.hudson.edu

In addition to the tenant's application hostnames, Grasshopper also needs hostnames for the global administration UI and for the Shibboleth SP (see below). This is something that tenants don't have to think about and is only an infrastructure issue.

Grasshopper is able to connect incoming HTTP requests to the correct application and return the appropriate data.

# Authentication

Grasshopper supports two methods of authentication:

## Local authentication
Users log in by providing a username and password. The usernames and passwords are stored in the Grasshopper database.

## Shibboleth authentication
The application integrates with the tenant's Shibboleth Identity Provider. This means no user accounts need to be created in Grasshopper, the organisation retains control over usernames and passwords and can come and go as they please.

The grasshopper's Service Provider only needs to be registered with the tenant's Shibboleth Identity Provider.

# REST APIs

Something that might not be obvious at first is that Grasshopper does not have a user interface. It's only way of communicating data is through the REST APIs. User interfaces are then built on top of these APIs. See https://github.com/fronteerio/grasshopper-ui for an example UI.
All the REST APIs have been extensively documented, this documentation can be reached at `/docs` on any URL that points to a Grasshopper instance.

# Data model

## Events, Series and Organisational Units

These are the names of the models in the back-end. They contain the information to list and categorise events in the application.

### Events

An `event` is a singular unit that contains information about an event. It contains:
 - some basic information such as a `displayName`, `description`, `notes`, ...
 - when the event takes place (`start` and `end` dates)
 - where it takes place (`location`)
 - by whom it's organised (`organisers`)

### Series

A `series` lists events that logically belong together. In the case of a `timetable` application, this could be a workshop that's held every Tuesday at 10 in the first term.
It has basic information such as a `displayName` and a `description` but most importantly groups the correct events

### Organisational units

These are used to provide (hierarchical) structure to the series and events. Each organisational unit can contain multiple series and/or events.

For example, the timetable application has identified the following *types* of organisational units:
- course
- subject (optional)
- part
- module

These organisational units all nest into each other. Meaning that a course can have multiple subjects, a subject can have multiple parts and a part can have multiple modules.

For example, a course *with* a subject could be modelled as such:
* Asian and Middle Eastern studies (`course`)
  * Chinese Studies (`subject`)
    * Part IA (`part`)
      * C.4 Modern Chinese Translation and writing (`module`)
        * Chinese writing (`series`)
          * Thursday Oct 22 (`event`)
          * Thursday Oct 29 (`event`)
        * Chinese translation (`series`)
          * Thursday Oct 20 (`event`)
          * Thursday Oct 27 (`event`)

Most courses don't need subjects however and can be modelled like so:
* Archeology `(course)`
  * MPhil `(part)`
    * GO1. Research Skills `(module)`
      * Field trip skills `(series)`
        * Wednesday Nov 2 `(event)`
        * Thursday Nov 3 `(event)`
      * Seminar skills `(series)`
        * Friday Nov 11 `(event)`
        * Wednesday Nov 16 `(event)`



## Users and roles

Grasshopper distinguishes the following roles:
 - Global administrator
 - Application administrator
 - Organisational editor
 - Application user ("regular user")

1. Global administrator
This is typically someone who manages the infrastructure and is able to create new tenants and applications. Organisations don't get these rights.

2. Application administrator
Typically this is someone who works at a helpdesk within the organisation and is supporting their students and faculty.

3. Organisational editor
This is someone who has been given edit rights to manage certain organisational units. In the case of a timetable application, this could be a departmental administrator tasked with updating the timetable for one of their courses.

4. Application user ("regular user")
These are users who can log onto the application, browse the available data and add series to their calendar. They don't have any rights to edit data and are considered to explore the available data.