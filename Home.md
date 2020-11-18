# Introduction
This JobsFollower web application will provide a tool that is used by job seekers to coordinate their job searching activities and communicate effectively with recruiters and potential employers. 

When seeking employment, it is not uncommon to find yourself managing several opportunities at the same time.  Each one has its own specific requirements, and each one may at different stages in the process. 

Under these conditions, it can become difficult to remember where you are in the process.  Many times, there is a next step that must be taken, and it can become difficult keeping track of the tasks you need to perform to keep the process flowing. 

This application will assist with that difficulty and improve the effectiveness of your job search. 

The job seeker is the primary user.  It can be used by a job seeker as the only user.  However, if a job seeker is working with one or many recruiters, the application will allow them to coordinate those recruiters.

# User Stories
## Adding a New Job Opportunity
User can add a new job opportunity by filling out a reactive form that includes information like company name, contact person, job title, job identifier. 
## View List Of Job Opportunities Being Tracked
 User can view a list of all jobs that he or she is tracking.  Each list item can be clicked on to bring up details. 
## Edit Job Status
User is presented with a list of possible statuses from which they may choose the status of a specific job opportunity. 
## Upload A Resume
User can drag or navigate to and select a resume in PDF, text, or MS Word format. 
## Create A Cover Letter
User is presented with an edit screen where they may create cover letter.  The cover letter will be stored in the system. 
## Send Email Application
User is presented with a screen from which they may choose to include their profile, cover letter and resume in an email to a job opportunity’s reviewer.
## Job Seeker Profile
User is presented with a screen where they may list their skills, their contact information, their experience, etc. 
## Role Management
A user can be a job seeker, a recruiter, or perhaps some other role.  Who is the “master” role that has all privileges?  What capabilities are assigned to different roles.
## Application Questions
Modern online applications sometimes require the job seeker to answer questions. For example, 
* Please read the job description and tell me why you would be an amazing fit.
* Please tell me your ideal salary for this position.
* How many years of .NET experience?
* What is your reason for seeking a new opportunity?
The user will be presented with a Question and Answer form where they can enter the question they have been asked and provide an answer.  The user can then store the Q&A for later retrieval for when the next application asks a similar question.
# Bonus Features
* The ability to keep different versions of resume, each one targeted at a specific type of job.
* Notifications – notify users of key changes like new job added, job status change, etc.
* Messaging – an ability to leave messages among the various users.
* Workflow – the ability to define a workflow that assigns tasks to users based on their role.
* Dashboard – One central “home” page that shows the most important information related to the job seeker’s search.
* Recruiters – the ability for a job seeker to work with several different recruiters, and keep jobs separated by recruiter.  In other words, a recruiter may only see and interact with the jobs they are responsible for.  In fact, a recruiter should not even be aware that other recruiters are being used.
# Expansion
* Build the app so that it can be used by a recruiting organization to manage the job seekers they are working with.  In this implementation of the tool, the recruiter would be the primary user, and the job seeker would be secondary. 