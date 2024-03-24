# High-Level Context Diagram
![Blank diagram (1)](https://github.com/gcivil-nyu-org/INT2-Monday-Spring2024-Team-2/assets/61347723/e4cbd9b7-d7f2-4280-b260-27616e1795db)

# User Personas
### Persona 1: The Student/The Parent
* Goals: To find an affordable, qualified tutor who can offer personalized, weekly online tutoring sessions to help students understand concepts better and assist with homework.
* Needs and Behaviors: Students/Parents need an easy-to-use platform where they can quickly find a tutor who matches specific requirements for subject expertise, availability, and teaching style. They value the ability to read reviews and ratings to ensure the tutor's quality and reliability.
* How TutorNYU Helps: TutorNYU allows student/parent to search for NYU students specializing in subjects and domains, filter based on availability and budget, and read reviews from other students. Students/parents can easily schedule and reschedule sessions as needed and communicate with tutor through the platform.

### Persona 2: The Tutor
* Goals: To connect with students/parents needing help in academics, share their knowledge, and earn some income while studying.
* Needs and Behaviors: Tutors need a platform that allows them to easily set up a tutor profile, list their expertise, availability, and rates, and manage tutoring schedules. They value the ability to receive and manage tutoring requests efficiently.
* How TutorNYU Helps: TutorNYU provides tutors with a platform to create a detailed profile, showcase their qualifications, and connect with students. They can accept, decline, or reschedule tutoring requests and communicate with their students/parents through the platform, making the tutoring process seamless

# Epics

## Register and Authenticate Users - Student/Parent and Tutor 

* As a user, I want to see a clear and intuitive navigation menu, so that I can easily explore different sections of the application.
* As a user, I want to view key information on the homepage, so that I can quickly understand the purpose and offerings of the website. 

Students and Parents can register their account using email and password to access the website. They can also reset their password in case they forget their password. They can also login to edit their profile.
* As a student/parent, I want to register an account using my email address and password I provide.
* As a student/parent, I want to be able to verify my email by receiving a verification email and follow the link to verify my account.
* As a student/parent, I want to login to the website using my email and password.
* As a student/parent, I want to reset my password through email in case I forget my password.
* As a student/parent, I want to create my account profile with my basic information such as name, school and grade level.

Tutors can register their account by using their NYU email address and providing a password. They can reset their password through the email address. They can also edit their account profile. Notice they have to use a NYU email address to verify their identity as a student of NYU.
* As a tutor, I want to register an account using my NYU email address and password I provide.
* As a tutor, I want to be able to verify my email by receiving a verification email and follow the link to verify my account.
* As a tutor, I want to login to the website using my email and password.
* As a tutor, I want to reset my password through email in case I forget my password.
* As a tutor, I want to create my account profile by providing my essential information including my biography, educational background, expertise in subjects, availability, etc. 

## View & Edit Profile -Student/Parent and Tutor 
Upon registering, students/parents and tutors are prompted to fill out their profiles with essential information such as grade, age, interested subjects, a brief introduction, and preferred class format. This initial step facilitates a mutual understanding between students/parents and tutors before deciding to engage with each other for classes. The system allows for profile updates at any time, ensuring that all users can maintain accurate and current information to support informed decision-making and effective educational connections.
* As a student/parent, I want to show my basic information to tutors including my school, grade level, preferred study mode and so on.
* As a student/parent, I want to be able to edit my profile information as needed.
* As a student/parent, I want to be able to upload a profile picture. 
* As a student/parent, I want to explore tutor profiles to identify the ideal match for my educational requirements.
* As a tutor, I want to show my information to attract students including my bio, educational background, expertise, etc. 
* As a tutor, I want to be able to and edit my own profile information as needed.
* As a tutor, I want to be able to upload a profile picture. 
* As a tutor, I want to view the student's profiles so I can better understand the student's needs.

## Review & Rate the Tutor - Student/Parent
Student/Parents can rate the tutor after having a session with the tutor. Student/Parent can also write a review of the tutor. If they do not specify the rate it will be automatically the best score. 
* As a student/parent, I want to be able to submit a review and assign rating to the tutor. 
* As a tutor, I want to be able to view reviews and rating I received from students.
* As a student/parent, I want to be able to view tutors' reviews and ratings on their profile page when I choose tutors. 

## Private messaging -Student/Parent and Tutor
Students/parents and tutors can message each other to reach consensus about a class. The messages are private ones, only can be viewed by the tutor and the student/parent. A student/parent can send a message to ant tutor they are interested, and the tutor can apply to any student/parent who has sent a message to him/her.
* As a student/parent, I want to send messages to a tutor that I have already scheduled a session with. 
* As a tutor, I want to be able to communicate with students/parents to discuss session details, address questions, and provide additional information if needed.

## View Sessions - Student/Parent and Tutor
Students and Parents can view the sessions they have with tutors after logging in to their account. They can check the place and time of the session. They can also leave a review and rating to the tutor after the session is done. They can also cancel their session on their side 24 hours before the session starts.
* As a student/parent, I want to view sessions with my account and check session information.
* As a student/parent, I want to be able to cancel a session 24 hours before it starts.
* As a student/parent, I want to rate the tutor and leave a review after the session is completed.

Tutors can create and view the sessions with their account logged in. They can check the time and place of the session. They can also cancel the session 24 hours before it starts.
* As a tutor, I want to view the sessions I have created and check the session information.
* As a tutor, I want to cancel my sessions 24 hours before it starts. 

## Schedule tutoring session -Student/Parent and Tutor
Students/parents have the capability to initiate tutoring session requests to tutors they find suitable. Within these requests, they must provide basic yet crucial details such as the subject, desired date and time, preferred format of the session, and a brief outline of their expectations. 
* As a student/parent, I want to initiate a tutoring session request to a selected tutor, specifying the subject, preferred date and time, preferred session format (e.g., in-person or online), and include a brief outline of expectations.
* As a student/parent, I want to view a list of tutoring session requests that I have sent, along with their current status (accepted or declined).
* As a student/parent, I want to be able to cancel my session requests.
* As a student/parent, I want to be able to add attachments with my session requests so the tutor can understand my needs better.
* (MLP) As a student/parent, I want to receive notifications when my request get accepted or declined by the tutor. 


On the other side, tutors receive these requests and have the authority to sift through them, making informed decisions to either accept or decline based on their availability, expertise, and alignment with the student's needs. This process ensures a structured and efficient way to arrange tutoring sessions that meet both parties' requirements and expectations.
* As a tutor, I want the ability to set and update my availability for tutoring sessions, indicating the days and times when I am open to accepting sessions.
* As a tutor, I want to receive tutoring session requests from students/parents, including details like subject, preferred date and time, session format, and any additional expectations.
* As a tutor, I want to review the details of each tutoring session request, considering factors like my availability, expertise, and alignment with the student's needs.
* As a tutor, I want the option to accept or decline tutoring session requests based on my availability and expertise.
* As a tutor, I want to be able to download the files that students attached in their request. 
* (MLP) As a tutor, I want to receive notifications when I receive a tutoring session request from a student/parent. 


## Search & filter -Student/Parent
Students/parents are able to search and filter tutors based on their requirement. We will use the information provided in tutors' profile to match the most suitable options to students/parents. The filters include but not limit to subject, level, class format, location (for in-person sessions), and salary range. 
* As a student/parent, I want to quickly search for tutors based on academic requirements, such as subject and grade level.
* As a student/parent, I want to filter tutors based on session preferences, such as location and class format (online/ in person).
* As a student/parent, I want to filter tutors based on my budget by specifying an hourly rate range.
* As a student/parent, I want to filter tutors based on their ratings. 
* As a student/parent, I want to sort tutors by their ratings (from highest to lowest).
* As a student/parent, I want to sort tutors by their hourly rate (from highest to lowest and vice versa). 
* As a student/parent, I want to be able to save tutors that I like by clicking the like button.
* As a student/parent, I want to be able to view a list of tutors that I saved. 
* (MLP) As a student/parents, I want to be able to see my search history. 


