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
