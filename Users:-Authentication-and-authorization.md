# Authentication

Grasshopper supports two methods of authentication:

## Local authentication
Users log in by providing a username and password. The usernames and passwords are stored in the Grasshopper database.

## Shibboleth authentication
The application integrates with the tenant's Shibboleth Identity Provider. This means no user accounts need to be created in Grasshopper, the organisation retains control over usernames and passwords and can come and go as they please.

The grasshopper's Service Provider only needs to be registered with the tenant's Shibboleth Identity Provider.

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