# Idea #2: Testock
## Description
When learning to a test many students prefer to solve exams from previous semesters. This is a common and recommended approach. However, many exams in the Technion do not have a published official solution. Therefore, the students are learning from tests scans of other students. 

There are many disadvantages in the current state:
* The scans are uploaded by the students to different platforms such as Facebook groups, Faculty Google Drive and Dropbox. This cause a big mess and time-consuming.
* Many scans are hard to read.
* Many scans are not perfect (grade less than 100) and includes some mistakes.
* Every semester, similar discussions are repeated in the Facebook groups on specific questions.
* When solving the exams, the student needs to write himself a list of solved and unsolved exams.
* When a student wants to upload his test scan, he often wants to omit his ID number and empty pages.

Testock is a new platform for exams scans which tries to replace the other existing platforms.

## Features
### Social Network
Testock is more than just a smart drive, it is more like a social network. Each user can register to the website and create is own account. Then he can send messages to other users and more.

### Upload Scan
The main feature of our project - each user can upload his scan for a specific exam. The user specifies important details about the scan: total grade points received for each question and more. A PDF editor will be provided to the user enabling him to omit non-relevant pages from him scan and to add a colorful and informative cover.

### Rate Scan and Discussion
Every user can rate other scans by their readability and other aspects. For each question, there will be a discussion on the scanned solution. 

### Find Scans
Filtering the scans by faculty, course, semester, lecturer name, readability, grade.

### Additional Material
Each exam will be supported with the official questions and solution if found. There will be an option to add relevant material such as lecturers and tutorials. 

### Study Progress
Checklist which exams I've already solved and what is my progress (how ready am I for the exam).

### Better for the environment
Many exams have open material, therefore omitting redundant pages from the scans will reduce the number of printed papers.

### Generic solution
Testock will work not only for the computer faculty in the Technion. It will for each faculty, and even other universities!

### Points
For each action in the website, the user will receive points. Like a small competition - "who uploads the best scans?". A collaboration with ASAT is possible, allowing users to convert points to books or meals in Beit HaStudent.

## Frameworks
### [AngularJS](https://angularjs.org) - client side web app
### [Firebase](https://firebase.google.com/) - backend: database, cloud computations and storage
![](https://firebase.google.com/images/brand-guidelines/logo-standard.png)
Firebase is a mobile and web application development platform founded in 2011 and then acquired by Google in 2014. Firebase provides a variety of cloud services for mobile and web applications, and offers an SDK compatible with many environments such as Android, iOS, JavaScript and C++. This platform makes it very easy to develop advanced and complex functionalities.

#### Firebase Authentication
In Testock we want to have a user-based experience in order to allow users to rate, comment and ask questions about scans. We also want to have some details about the user who uploaded a scan, so we will need to maintain a database of users and we can do it with Firebase Authentication.
#### Firebase Firestore
#### Firebase Storage
#### Firebase 
### [HummusJS](https://github.com/galkahana/HummusJS) - for PDF manipulation