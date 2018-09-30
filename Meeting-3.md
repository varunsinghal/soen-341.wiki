# Meeting 3

**Date**: 22/9/2018  

**Start time** - 4:15 PM

**End time** - 6 PM

**Agenda**: User Login - UI design and back-end discussion.

### Attendees: 
* Kishor Tare 
* Ofreish 
* Dory Nakad 
* Ernest 
* Varun Singhal


**Meeting Notes**:

* Overall application behavior
  * Discussed about how to select a single child (in case of multiple children) as context and share it throughout the application. (To be taken up later in the sprint)

* UI design:
  * Login page discussed and the design was sketched for the front-end programmers to start coding.
  * Discussed how the toolbar is going to look like + how many pages we might have.
  * Discussed the navigation between pages.

* Back-end discussion:
  * Derived back-end database schema making sure we have a common login controller for both parent and teacher to login.'
  * Their will be 2 roles named (ROLE_TEACHER and ROLE_PARENT) which will be granted via spring-security auth controller.
  * Users table will have roles in the form of string.
  * Usage of JDBC connection based authentication in spring-security to validate credentials.
 
 
**Suggestion for next meeting:**

* Challenges which we may face while integrating UI and back-end for login to work.
* Come with coded design of the login page and the toolbar.
* In depth discussion of the feed story design for both parent and teacher.
                                         
