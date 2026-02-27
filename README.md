# ePariksha - Exam Management Portal

**Description:**

The ePariksha portal is a web application designed to streamline the process of conducting Multiple Choice Question (MCQ) based examinations. It provides a user-friendly interface for examinees, examiners, and administrators, catering to their specific needs and responsibilities. Built using HTML, jQuery, JavaScript, CSS for the frontend, and Java EE (Servlets, JSPs) with MS SQL Server for the backend, ePariksha ensures a robust and efficient exam management system.

**Release 1.0.1: Negative Marking Feature**

This release introduces a significant feature for Exam Scheduling by Examiner. Previously, exams conducted via ePariksha had a default marking scheme of +1 for each correct answer and no negative marking in case of wrong answers given by examinee. Now the examiner can create a custom marking scheme and thus the scope examinations that can be conducted via ePariksha has been widened. The logic of percentage calculation has been tuned with regards to custom marking scheme decided by the examiner.

**Key Features and Validations (Release 1.0.1):**

* **Negative Marking for each Wrong Answer:** The Examiner can specify if he wants to have negative marking in the examination. The students shall then be penalized for each question for which they give wrong answer. In case the examiner decides to not have negative marking for the examination he can specify 0 for the field.

* **Positive Marking for each Correct Answer:** The Examiner can specify the positive marks that each correct answer will weigh. These many marks will be added to the Total marks of the candidate for each correct answer he gives in the examination.

* **Validations:**
	* It is mandatory to specify the marks for each correct and wrong answer.
	* The marks awarded for each correct answer could not be kept equal to 0. 
	* The marks awarded for each correct answer could not be greater than or equal to marks awarded for each wrong answer.
	* The minimum passing marks for the student cannot be greater than the Total marks of the Examination.
       


**Release 1.1.0: Secure Question Paper Upload (Password-Protected ZIP with Validation and Extraction)**

This release introduces a significant security enhancement and improved workflow for question paper uploads. Previously, examiners uploaded question sheets as Excel files. Now, for enhanced data security, the system exclusively accepts password-protected ZIP archives. Upon successful validation and password verification, the system automatically extracts the Excel sheet from the ZIP and processes it for question import.

**Key Features and Validations (Release 1.1.0):**

* **Mandatory ZIP Upload:** Only ZIP files (.zip) are accepted for question paper uploads.
* **Password Protection Requirement:** All uploaded ZIP files must be password-protected.
* **Comprehensive Client-Side and Server-Side Validations:**
    * Checks for file upload presence.
    * Verifies that the uploaded file is a ZIP archive (.zip).
    * Ensures that a password is provided.
    * Confirms that the ZIP file is indeed password-protected.
    * Validates the entered password against the ZIP file.
* **Automatic Extraction and Excel Processing:** If the password is correct, the system automatically extracts the Excel sheet from the ZIP archive and processes it for question import.

**Installation:**

**1. Database Setup:**

* Install MS SQL Server on your system.
* Create a new database for ePariksha.

**2. Backend Configuration:**

* Open the backend project in your preferred Java EE development environment.
* Set up the database connection in the configuration file.

**3. Frontend Configuration:**

* Open the frontend files in a text editor or integrated development environment.
* Adjust any configuration parameters, such as API endpoints, if needed.

**4. Deployment:**

* Deploy the backend on a Java EE server (e.g., Apache Tomcat).
* Host the frontend files on a web server or integrate them with the backend deployment.

**Usage:**

**Examinee:**

* Log in using the unique ID and password.
* View and attempt active exams within the specified time duration.

**Examiner:**

* Log in using the assigned credentials.
* Schedule exams for examinees based on modules.
* Manage student information, modules, and associated questions (now via password-protected ZIP).
* Search for exam results based on module and date.
* Change the password of examinees.

**Admin:**

* Log in using admin credentials.
* Manage course coordinators/users.
* Add, edit, and reset passwords for course coordinators/users.
* Manage courses, modules, and examiners.
* View results for a specific module by selecting course, module, and exam date.
* View and edit personal details.
* Switch to the course coordinator/examiner role for a particular course.

**Features:**

* Role-based dashboards for examinee, examiner, and admin.
* Exam scheduling and management for examiners.
* User authentication with unique IDs and passwords.
* Detailed result analysis for administrators.
* Password management for all roles.
* Dynamic course and module management.
* **Secure Question Paper Upload (Release 1.1.0):** Password protected zip upload with robust validations and automatic excel extraction and upload.