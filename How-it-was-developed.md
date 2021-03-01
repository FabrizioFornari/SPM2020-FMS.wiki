This application was developed as a [[Maven]] project adopting some of the most common [[DevOps]] technologies and Scrum principles and rules.  
Following the so called Continuous Integration practice, an emphasis was placed on testing both the backend (with [[JUnit]]) and the frontend (with [[Selenium]]).  
Continuous Integration is the process of automating the build and testing of code every time a team member commits changes to version control.  
Committing code triggers an automated build system to grab the latest code from the shared repository and to build, test, and validate the full master branch.  
For this purpose, a remote [[Jenkins]] instance was created and “webhooked” with this GitHub repository, in order to have a tool that monitored our version control system for changes.  
We setted up two different (but related) Jenkins jobs:  the first to automatically build and run JUnit tests after a git push to the remote repository and, if succeeding, to deploy the application; the second to run all the Selenium acceptance tests as a post-build action of the first job.  
An email alert notification was setted up in order to immediately notify every component of the group whenever any changes in the GitHub repository caused the build to fail.
