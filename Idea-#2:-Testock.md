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
### Client-side app
#### 1. [Angular](https://angular.io/) - best option
![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/cf/Angular_full_color_logo.svg/250px-Angular_full_color_logo.svg.png)

Angular is a TypeScript-based open-source front-end web application platform. It is a platform that makes it easy to build applications with the web. Angular combines declarative templates, dependency injection, end to end tooling, and integrated best practices to solve development challenges. Angular empowers developers to build applications that live on the web, mobile, or the desktop

### Back-end
#### 1. [Firebase](https://firebase.google.com/) - best option
![](https://firebase.google.com/images/brand-guidelines/logo-standard.png)
Firebase is a mobile and web application development platform founded in 2011 and then acquired by Google in 2014. Firebase provides a variety of cloud services for mobile and web applications, and offers an SDK compatible with many environments such as Android, iOS, JavaScript and C++. This platform makes it very easy to develop advanced and complex functionalities. **Firebase is available for free under some capacity limitations (We are not expected to exceed the limits for this project)**

##### Firebase Authentication
In Testock we want to have a user-based experience in order to allow users to rate, comment and ask questions about scans. We also want to have some details about the user who uploaded a scan, so we will need to maintain a database of users and we can do it with Firebase Authentication. It also enables us to let users login with their Google/Facebook account automatically.
##### Firebase Firestore
In Testock we will need a database to store non-media user-generated content, such as questions, comments, scans meta data and courses. For this we will use Firebase Firestore, a flexible, scalable NoSQL cloud database to store and sync data for client-side applications.
##### Firebase Storage
In Testock we will need to store the scans themselves in the cloud, and for this we want to use Firebase Storage. It is a cloud service for storing user-generated media and behaves like a remote file system that can be accessed from every client.
##### Firebase Cloud Functions
In Testock we want to save resources on the client side, so we will want to make some computations and data processing in the cloud. Firebase Cloud Functions allows us to define NodeJS functions to run on the cloud with various triggers.

#### 2. [Parse](https://parseplatform.org/)
Parse Server is an open source version of the Parse backend that can be deployed to any infrastructure that can run Node.js. The source is available on a GitHub repo. 

* Parse Server is not dependent on the hosted Parse backend.
* Parse Server uses MongoDB directly, and is not dependent on the Parse hosted database.
* You can migrate an existing app to your own infrastructure.
* You can develop and test your app locally using Node.

However, Parse stopped developing in January 2017 and as time goes by losing its compatibility with modern platforms and environments. For this reason, it is difficult to find support and documentations for Parse online.
## PDF Manipulation Frameworks
### 1. [HummusJS](https://github.com/galkahana/HummusJS)
Hummus is a NodeJS module for Creating, Parsing and Modifying PDF files and streams.
The module has the following set of features:
1. Create new PDF files, Modify existing ones.
1. Display JPG, PNG and TIFF images. 1 BIT tiffs and grayscale may be used as image and color maps for fancy display. Transparent PNG images are supported.
1. Show text using True Type, Open Type and Type 1 fonts (that's ttf,otf, pfb/pfm, dfont, ttc).
1. Draw primitives.
1. Define reusable graphics using XObject Forms.
1. Embed other PDF files into your PDF with many options around how to do that. From simple appending of pages from another PDF, through creating re-placable content out of pages from another PDF, to copying basic building blocks of the other PDF. And it's OK to merge and interleave content from multiple PDFs. no problem.
1. Parse PDFs
   1. Get basic info about the PDF file and it's pages.
   1. Read form values. see here.
   1. Read all text from a PDF file. see here.
   1. Access the lower level PDF constructs, to allow you to read anything inside the PDF file.
1. When modifying a PDF you can add new pages to it with new content, or place content on top of existing page content. And much more - for example this explains how to fill PDF forms with modification.
1. You can write to either file or stream. Particularly you can write directly to the response stream, saving you the need to maintain files for dynamically generated PDFs. You can implement your own custom streams
1. You can also read JPGs, TIFFS, PDFs from custom streams implementations. natively the library supports files, but you don't have to stick just to that (unfortunately, fonts, at this point must still be files).
1. In addition to the high level features the module provides powerful access to the low level building blocks of the PDF in both reading and writing, so essentially you can do anything PDF.

### 2. [PDFKit](http://pdfkit.org/)
PDFKit is a PDF document generation library for Node and the browser that makes creating complex, multi-page, printable documents easy. It's written in CoffeeScript, but you can choose to use the API in plain 'ol JavaScript if you like. The API embraces chainability, and includes both low level functions as well as abstractions for higher level functionality. The PDFKit API is designed to be simple, so generating complex documents is often as simple as a few function calls.
However, PDFKit doesn't allow advanced manipulations, such as removing pages from PDFs.