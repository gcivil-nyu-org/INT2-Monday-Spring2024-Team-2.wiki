# High-Level Context Diagram

# User Personas

# Epics

## Account Registration & Authentication - Student/Parent and Tutor 
**_(if it's the same for student/parent and tutor, maybe we can just combine them and say "for a user"?)_**

Students and Parents can register their account using email and password to access the website. They can also reset their password in case they forget their password. They can also login to edit their profile.
* As a student/parent, I want to register an account using my email address and password I provide.
* As a student/parent, I want to login to the website using my email and password.
* As a student/parent, I want to reset my password through email in case I forget my password.
* As a student/parent, I want to create my account profile. **_(maybe move this under Profile?)_**

Tutors can register their account by using their NYU email address and providing a password. They can reset their password through the email address. They can also edit their account profile. Notice they have to use a NYU email address to verify their identity as a student of NYU.
* As a tutor, I want to register an account using my NYU email address and password I provide.
* As a tutor, I want to login to the website using my email and password.
* As a tutor, I want to reset my password through email in case I forget my password.
* As a tutor, I want to create my account profile. **_(maybe move this under Profile?)_**

## View Tutor Profile -Student/Parent
Students/parents can view detailed tutor information in the tutor's profile page. It displays some basic information including name, zip code, education, subjects the tutor covers, charging policies, time schedule. It also provides other users’ feedback including ratings and reviews.
* As a student/parent, I want to explore tutor profiles to identify the ideal match for my educational requirements.

## View Student Profile -Tutor
Tutors can view detailed student information in the student's profile page when the tutor receives a class request from a student. It displays some basic information including name, grade, zip code, description, etc.
* As a tutor, I want to view the student's profiles so I can better understand the student's needs.

## View & Edit Profile -Student/Parent and Tutor 
**_(maybe we can combine this with view profile?)_**
Upon registering, students/parents and tutors are prompted to fill out their profiles with essential information such as grade, age, interested subjects, a brief introduction, and preferred class format. This initial step facilitates a mutual understanding between students/parents and tutors before deciding to engage with each other for classes. The system allows for profile updates at any time, ensuring that all users can maintain accurate and current information to support informed decision-making and effective educational connections.
* As a student/parent, I want to show my basic information to tutors, see tutors' profile before selection, and edit my own profile as needed.
* As a student/parent, I want to explore tutor profiles to identify the ideal match for my educational requirements.
* As a tutor, I want to show my information to attract students, check students' profile before accepting the request, and edit my own profile as needed.
* As a tutor, I want to view the student's profiles so I can better understand the student's needs.

## Review & Rate the Tutor - Student/Parent
Student/Parents can rate the tutor after having a session with the tutor. Student/Parent can also write a review of the tutor. If they do not specify the rate it will be automatically the best score. 
* As a student/parent, I want to be able to submit a review and assign rating to the tutor. 

## Private messaging -Student/Parent and Tutor
Students/parents and tutors can message each other to reach consensus about a class. The messages are private ones, only can be viewed by the tutor and the student/parent. A student/parent can send a message to ant tutor they are interested, and the tutor can apply to any student/parent who has sent a message to him/her.
* As a student/parent, I want to send messages to a tutor that I have already scheduled a session with. 
* As a tutor, I want to reply to messages that students/parents have sent to me. 

## View Sessions - Student/Parent and Tutor
Students and Parents can view the sessions they have with tutors after logging in to their account. They can check the place and time of the session. They can also leave a review and rating to the tutor after the session is done. They can also cancel their session on their side 12 hours before the session starts.
* As a student/parent, I want to view sessions with my account and check session information. **_(session information includes Subject, Lesson Type, Location, Date, Time)_**
* As a student/parent, I want to be able to cancel a session 12 hours before it starts. **_(should we allow cancelling before the session starts?)_**
* As a student/parent, I want to rate the tutor and leave a review after the session is completed.

Tutors can create and view the sessions with their account logged in. They can check the time and place of the session. They can also cancel the session 12 hours before it starts.
* As a tutor, I want to view the sessions I have created and check the session information. **_(same as above)_**
* As a tutor, I want to cancel my sessions 12 hours before it starts. **_(should we allow tutor canceling?)_**

## Schedule tutoring session -Student/Parent and Tutor
Students/parents have the capability to initiate tutoring session requests to tutors they find suitable. Within these requests, they must provide basic yet crucial details such as the subject, desired date and time, preferred format of the session, and a brief outline of their expectations. On the other side, tutors receive these requests and have the authority to sift through them, making informed decisions to either accept or decline based on their availability, expertise, and alignment with the student's needs. This process ensures a structured and efficient way to arrange tutoring sessions that meet both parties' requirements and expectations.
* As a student/parent, I want to send the tutoring session request to tutors I consider suitable with detailed information, like subject, time, location etc.
* As a tutor, I want to be able to manage the requests from student/parent.

## Search & filter -Student/Parent
Students/parents are able to search and filter tutors based on their requirement. We will use the information provided in tutors' profile to match the most suitable options to students/parents. The filters include but not limit to subject, level, class format, location (for in-person sessions), and salary range. 
* As a student/parent, I want to quickly and efficiently filter tutors based on my specific requirements such as subject, level, class format, location, and salary range.


