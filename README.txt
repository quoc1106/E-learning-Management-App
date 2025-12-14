================================================================================
  E-LEARNING MANAGEMENT SYSTEM - PROJECT README
  Cross-Platform Development Final Project
================================================================================

PROJECT INFORMATION
-------------------
Project Name: E-Learning Management System
Platform: Flutter (Web, Windows, Android, iOS)
Backend: Firebase (Authentication, Firestore, Cloud Storage, Cloud Functions)
Repository: https://github.com/Katie-217/E-learning-Management-App
Branch: management_system


================================================================================
1. BUILDING AND RUNNING INSTRUCTIONS
================================================================================

PREREQUISITES
-------------
Before running the project, ensure you have:

1. Flutter SDK (version 3.5.0 or higher)
   Download: https://flutter.dev/docs/get-started/install
   Verify: flutter --version

2. Dart SDK (comes with Flutter)

3. IDE: Visual Studio Code or Android Studio with Flutter plugin

4. Git (for cloning repository)

5. Node.js v20.x (REQUIRED for Cloud Functions)
   Download: https://nodejs.org/en/download/
   Verify: node --version (should show v20.x)
   Note: Cloud Functions require Node.js 20 - other versions may not work

6. Firebase CLI (REQUIRED for deploying Cloud Functions)
   Install: npm install -g firebase-tools
   Verify: firebase --version


INSTALLATION STEPS
------------------

⚠️ IMPORTANT: The project has been cleaned to reduce file size.
   The following folders have been removed and need to be reinstalled:
   - functions/node_modules (~105 MB)
   - functions/lib (compiled TypeScript)
   - build/ (Flutter build artifacts)
   - .dart_tool/ (Flutter analysis cache)

Step 1: Extract the Project
-----------------------------
Extract the compressed file to your working directory.
Example: D:\Projects\E-learning-Management-App\


Step 2: Open Terminal/Command Prompt
-------------------------------------
Navigate to the project root directory:
cd D:\Projects\E-learning-Management-App


Step 3: Install Cloud Functions Dependencies (CRITICAL STEP)
-------------------------------------------------------------
⚠️ MUST DO THIS FIRST before running the app!

Windows PowerShell:
cd functions; npm install; cd ..

Mac/Linux Terminal:
cd functions && npm install && cd ..

What this does:
- Installs 567 packages specified in functions/package.json
- Creates functions/node_modules folder (~105 MB)
- Installs dependencies for Cloud Functions:
  * firebase-functions v5.0.0 (Cloud Functions runtime)
  * firebase-admin v12.0.0 (Firebase Admin SDK)
  * nodemailer v7.0.11 (Email notifications)
  * cheerio v1.0.0-rc.12 (Link preview parser)
  * node-fetch v2.7.0 (HTTP client)
  * typescript v5.2.0 (TypeScript compiler)

Expected time: 15-20 seconds (with good internet)
Expected warnings: Some packages may show deprecation warnings - these are normal

✅ Success indicator: You should see "added 567 packages" message

❌ Without this step, the following features will NOT work:
- Email notifications (assignments, quizzes, materials)
- Auto-grading for quizzes
- Material tracking
- Link preview in announcements
- Assignment submission notifications


Step 4: Install Flutter Dependencies
-------------------------------------
flutter pub get

What this does:
- Downloads all Dart/Flutter packages specified in pubspec.yaml
- Creates .dart_tool/ folder
- Updates pubspec.lock file

Expected time: 10-15 seconds
Expected output: "Got dependencies!" message

Note: You may see warnings about outdated packages - these are safe to ignore


Step 5: Build Cloud Functions (Optional but Recommended)
---------------------------------------------------------
Compile TypeScript to JavaScript:

cd functions
npm run build
cd ..

This creates functions/lib/ folder with compiled JavaScript code.

Note: Cloud Functions are already deployed on Firebase, so this step
      is optional for just running the app. Only needed if you want
      to deploy new Cloud Functions.


Step 6: Configure Syncfusion License (IMPORTANT)
-------------------------------------------------
The project uses Syncfusion PDF Viewer which requires a license key.

Option A (Recommended): Use existing license in code
- The project already includes a license key in lib/main.dart
- No action needed

Option B: Use your own license
1. Register at: https://www.syncfusion.com/account/register
2. Get FREE Community License (for students/individuals)
3. Copy your license key
4. Open lib/main.dart
5. Replace line 52 with your key:
   SyncfusionLicense.registerLicense('YOUR_LICENSE_KEY_HERE');


Step 7: Run the Application
----------------------------

FOR WEB (RECOMMENDED FOR EVALUATION):
------------------------------------
flutter run -d chrome

The app will open in Chrome browser at http://localhost:xxxxx


FOR WINDOWS DESKTOP:
-------------------
flutter run -d windows


FOR ANDROID (requires emulator or physical device):
--------------------------------------------------
1. Start Android emulator or connect device
2. flutter run


BUILD FOR PRODUCTION (Optional):
--------------------------------

Build Web:
---------
flutter build web --release
Output: build/web/

Build Windows:
-------------
flutter build windows --release
Output: build/windows/runner/Release/

Build Android APK:
-----------------
flutter build apk --release
Output: build/app/outputs/flutter-apk/app-release.apk


================================================================================
2. SERVER AND LOGIN INFORMATION
================================================================================

FIREBASE PROJECT DETAILS
-------------------------
Project ID: e-learning-management-79797
Region: us-central1
Authentication: Email/Password + Google Sign-In
Database: Cloud Firestore
Storage: Firebase Storage
Functions: Cloud Functions (Node.js, TypeScript)

IMPORTANT NOTE:
- All Firebase configuration is already integrated in the project
- No additional Firebase setup required for evaluation
- The app connects to our production Firebase backend


CLOUD FUNCTIONS STATUS
----------------------
✅ Deployed and Active Functions:

1. Assignment System:
   - onAssignmentWritten: Auto-create student trackers when assignment created
   - submitAssignment: Handle assignment submissions
   - returnAssignmentGrades: Bulk return grades + send email notifications

2. Quiz System:
   - onQuizCreated: Auto-create quiz trackers + send notifications
   - onQuizSubmissionCompleted: Auto-grade quizzes + send email results
   - startQuiz: Initialize quiz session
   - createQuizTrackers: Manually create trackers

3. Material System:
   - onMaterialCreated: Auto-create material trackers for students

4. User Management:
   - bulkCreateUsers: Create multiple users from CSV import
   - updateStudentEmailV2: Update student email safely
   - deleteStudentCompletely: Cascade delete user and all data

5. Utilities:
   - fetchLinkPreview: Get metadata for link attachments
   - healthCheck: Monitor function status


================================================================================
3. TEST ACCOUNTS WITH PRE-LOADED DATA AND WEBSITE
================================================================================
LINK DEPLOY: 1. https://e-learning-management-79797.web.app
             2.  https://e-learning-management-79797.firebaseapp.com


INSTRUCTOR ACCOUNTS (For Teachers to Test)
------------------------------------------

Account 1: Instructor
-----------------------------
account: admin
Password: admin
Role: Instructor


Account 2: Student
-------------------------------
Email: quoctren358@gmail.com
Password: 123456

Pre-loaded Data:
- 2 Active Courses
- Fewer assignments/quizzes for lighter testing


Features to Test:
✓ View Enrolled Courses
✓ Submit Assignments (upload files, add links)
✓ Take Quizzes (timed, auto-graded)
✓ View/Download Materials
✓ View Grades and Feedback
✓ Receive Notifications


================================================================================
4. APPLICATION USAGE GUIDE FOR EVALUATION
================================================================================

RECOMMENDED EVALUATION FLOW
----------------------------

Step 1: Login as Instructor (instructor1@example.com)
-----------------------------------------------------
1. Open application
2. Login with instructor credentials
3. You'll see Instructor Dashboard with course overview


Step 2: Test Course Management
------------------------------
1. Navigate to "Courses" tab
2. Click on "Introduction to Programming (CS101)"
3. Explore tabs:
   - Classwork Tab: View assignments, quizzes, materials
   - Groups Tab: View student groups
   - Grades Tab: View grade book
   - People Tab: View enrolled students


Step 3: Test Assignment Features
--------------------------------
1. Go to Classwork Tab → Assignments
2. Click "Create Assignment" button
3. Fill in details:
   - Title: "Test Assignment"
   - Description: "This is a test"
   - Due Date: Select future date
   - Max Points: 100
   - Upload file or add link
   - Select target groups
4. Click "Publish"
5. Result: Assignment created, student trackers auto-generated, notifications sent


Step 4: Test Grading System
---------------------------
1. Go to Grades Tab
2. Select an assignment with submissions
3. Click on a student's row
4. Enter grade (0-100) and feedback
5. Click "Save"
6. Click "Return Grades" button
7. Result: Grades returned, emails sent to students


Step 5: Test Quiz System
------------------------
1. Go to Classwork Tab → Quizzes
2. Click "Create Quiz" button
3. Fill in quiz details:
   - Title: "Test Quiz"
   - Duration: 30 minutes
   - Max Attempts: 2
   - Points: 100
   - Select groups
4. Add questions from Question Bank
5. Publish quiz
6. Result: Quiz created, trackers generated, notifications sent

To test auto-grading:
1. Logout and login as student1@example.com
2. Navigate to course
3. Click "Start Quiz"
4. Answer questions
5. Submit quiz
6. Result: Quiz auto-graded immediately, score shown, email sent


Step 6: Test Material Tracking
------------------------------
1. Login as instructor
2. Go to Classwork Tab → Materials
3. Upload a PDF file
4. Select target groups
5. Publish material
6. Go to Material Tracking section
7. View which students viewed/downloaded
8. Export tracking data to CSV


Step 7: Test Student Features
-----------------------------
1. Logout and login as student1@example.com
2. View Dashboard with enrolled courses
3. Click on a course
4. Test features:
   - View assignments
   - Submit assignment (upload files/links)
   - View materials (PDF viewer)
   - Take quiz (timed session)
   - View grades and feedback
   - Check notifications


Step 8: Test CSV Import/Export
------------------------------
IMPORT STUDENTS:
1. Login as instructor
2. Go to Course → People Tab
3. Click "Import CSV" button
4. Download sample CSV template
5. Upload CSV file with student data
6. Preview and confirm import
7. Result: Students created in Firebase Auth + enrolled in course

EXPORT GRADES:
1. Go to Grades Tab
2. Click "Export CSV" button
3. Select assignment
4. Download CSV file with all grades


Step 9: Test Semester System
----------------------------
1. Go to Settings/Admin Panel (if have admin access)
2. View Semester Management
3. Create new semester
4. Filter courses by semester
5. Import semester data from CSV


================================================================================
5. KEY FEATURES FOR EVALUATION
================================================================================

CORE FEATURES (Required)
------------------------
✅ User Authentication (Email/Password, Google Sign-In)
✅ Role-Based Access Control (Instructor, Student)
✅ Course Management (CRUD operations)
✅ Assignment System (Create, Submit, Grade)
✅ Quiz System (Create, Take, Auto-Grade)
✅ Material Management (Upload, View, Download)
✅ Grade Book (View, Edit, Export)
✅ Notifications (In-app, Email)
✅ Responsive Design (Desktop, Tablet, Mobile)
✅ Real-time Updates (Firestore streams)


ADVANCED FEATURES (Extra Points)
---------------------------------
🌟 Cloud Functions Integration (10+ functions deployed)
   - Auto-create trackers when assignment/quiz created
   - Auto-grade quizzes on submission
   - Send email notifications
   - Bulk operations (create users, return grades)

🌟 Material Tracking System
   - Track who viewed/downloaded materials
   - Export tracking data to CSV
   - Visual statistics

🌟 Assignment Tracker System
   - Denormalized data for performance
   - Real-time status updates
   - Submission history

🌟 CSV Import/Export System
   - Bulk create users from CSV
   - Import students to courses
   - Import semester data
   - Export grades to CSV

🌟 Semester Management System
   - Template-based semester creation
   - Semester filtering across app
   - Date range validation

🌟 Group Management System
   - Create groups within courses
   - Assign assignments/quizzes to specific groups
   - Group-based enrollment

🌟 PDF Viewer Integration
   - In-app PDF viewing with Syncfusion
   - Zoom, scroll, search functionality
   - No need to download files

🌟 Link Preview System
   - Cloud Function fetches link metadata
   - Display preview cards with images
   - Works for YouTube, news sites, etc.

🌟 Email Notification System
   - Automated emails via Nodemailer
   - Custom HTML templates
   - Sent for assignments, quizzes, grades

🌟 Question Bank System
   - Reusable questions by topic
   - Difficulty levels
   - Random selection for quizzes

🌟 Quiz Auto-Grading
   - Cloud Function grades on submission
   - Instant results
   - Email notification with score

🌟 Bulk Grade Return
   - Return grades to multiple students at once
   - Cloud Function sends individual emails
   - Parallel processing for speed

🌟 Material Statistics
   - View count per material
   - Download count per material
   - Student-level tracking

🌟 Clean Architecture
   - Feature-based folder structure
   - Separation of concerns
   - Repository pattern

🌟 State Management with Riverpod
   - StreamProvider for real-time data
   - FutureProvider for async operations
   - StateNotifier for complex state


OPTIONAL FEATURES IMPLEMENTED (Extra Points)
--------------------------------------------
✨ Multi-platform Support (Web, Windows, Android, iOS)
✨ Dark Mode UI (Modern design with dark theme)
✨ File Upload to Firebase Storage
✨ Link Attachments (files + links)
✨ Announcement System with attachments
✨ Calendar Integration (visual date selection)
✨ Search and Filter functionality
✨ Export to CSV (grades, students, tracking)
✨ Batch Operations (bulk create, bulk grade)
✨ Error Handling with user-friendly messages
✨ Loading States with skeleton screens
✨ Form Validation
✨ Toast Notifications
✨ Confirmation Dialogs
✨ Inline Editing
✨ Drag and Drop file upload


================================================================================
6. TROUBLESHOOTING GUIDE
================================================================================

COMMON ISSUES AND SOLUTIONS
----------------------------

Issue 1: "Syncfusion License Key Required"
------------------------------------------
Symptom: PDF viewer shows watermark or error
Solution:
- Use the license key already in lib/main.dart (line 52)
- Or get free license from syncfusion.com and replace it


Issue 2: "Firebase Initialization Failed"
-----------------------------------------
Symptom: App crashes on startup
Solution:
- Check internet connection
- Verify firebase_options.dart exists
- Run: flutter clean && flutter pub get


Issue 3: "Cloud Function Not Responding"
----------------------------------------
Symptom: No email sent, quiz not graded
Solution:
- Check Firebase Console → Functions tab
- Verify functions are deployed
- Check function logs for errors


Issue 4: "Hot Reload Not Working"
---------------------------------
Symptom: Code changes not reflected
Solution:
- Use Hot Restart (Shift + R) instead
- Or restart app completely


Issue 5: "Build Failed - Missing Dependencies"
----------------------------------------------
Symptom: Compilation errors
Solution:
flutter clean
flutter pub get
flutter run


Issue 6: "Cannot Login"
-----------------------
Symptom: "Invalid credentials" error
Solution:
- Verify email/password exactly as listed above
- Check internet connection
- Try different test account


Issue 7: "PDF Not Loading"
--------------------------
Symptom: Blank screen when opening PDF
Solution:
- Check file is uploaded to Firebase Storage
- Verify Storage Rules allow read access
- Try refreshing page


================================================================================
7. FIREBASE CONFIGURATION (FOR REFERENCE)
================================================================================

The project is already configured with Firebase. For reference:

Firestore Collections:
---------------------
- users: User profiles
- course_of_study: Courses
- enrollments: Course enrollments
- assignments: Assignment definitions
- assignment_trackers: Student assignment tracking
- submissions: Assignment submissions
- quizzes: Quiz definitions
- quiz_trackers: Student quiz tracking
- quiz_submissions: Quiz attempts
- questions: Question bank
- materials: Course materials
- material_trackers: Material tracking
- semesters: Semester definitions
- notifications: User notifications
- announcements: Course announcements

Storage Buckets:
---------------
- /assignments/{courseId}/{assignmentId}/{studentId}/
- /materials/{courseId}/{materialId}/
- /submissions/{assignmentId}/{studentId}/
- /profile_pictures/

Cloud Functions Endpoints:
-------------------------
Region: us-central1
Base URL: https://us-central1-e-learning-management-79797.cloudfunctions.net


================================================================================
8. PROJECT STRUCTURE OVERVIEW
================================================================================

lib/
├── main.dart                        # App entry point
├── firebase_options.dart            # Firebase configuration
│
├── core/                            # Core utilities
│   ├── config/
│   ├── utils/
│   └── constants/
│
├── domain/                          # Domain layer (models)
│   └── models/
│       ├── user_model.dart
│       ├── course_model.dart
│       ├── assignment_model.dart
│       ├── quiz_model.dart
│       └── ...
│
├── data/                            # Data layer (repositories)
│   ├── repositories/
│   │   ├── auth/
│   │   ├── course/
│   │   ├── assignment/
│   │   ├── quiz/
│   │   └── ...
│   └── services/
│
├── application/                     # Application layer (providers)
│   └── controllers/
│       ├── auth_controller.dart
│       ├── course_controller.dart
│       └── ...
│
├── presentation/                    # Presentation layer (UI)
│   ├── screens/
│   │   ├── instructor/
│   │   └── student/
│   └── widgets/
│
└── navigation/
    └── app_router.dart


Demo Video URL: [Your demo video link here]
Duration: [X minutes]
Content:
- Application overview
- Key features demonstration
- User workflow (instructor and student)


================================================================================
12. CONTACT INFORMATION
================================================================================

For questions or issues during evaluation:

Email: quocminhtran24032004@gmail.com
GitHub: https://github.com/Katie-217
Repository Issues: https://github.com/Katie-217/E-learning-Management-App/issues


================================================================================
11. EVALUATION CHECKLIST
================================================================================

For Teachers/Evaluators:

✅ Successfully built and ran the application
✅ Logged in as instructor
✅ Created a new assignment
✅ Created a new quiz
✅ Uploaded course material
✅ Graded a student submission
✅ Returned grades (email sent)
✅ Logged in as student
✅ Submitted an assignment
✅ Took a quiz (auto-graded)
✅ Viewed materials
✅ Received notifications
✅ Tested CSV import
✅ Tested CSV export
✅ Verified Cloud Functions working
✅ Checked material tracking
✅ Explored all UI screens


================================================================================
12. ADDITIONAL NOTES
================================================================================

Performance Considerations:
--------------------------
- The app uses Firestore real-time streams for live updates
- Large lists are paginated to prevent memory issues
- Images are cached for better performance
- Cloud Functions use parallel processing for speed

Security:
--------
- Firebase Security Rules enforce access control
- User roles validated server-side in Cloud Functions
- Sensitive operations require authentication
- Data validation on both client and server

Scalability:
-----------
- Cloud Functions scale automatically with demand
- Firestore indexes optimize query performance
- Storage uses CDN for fast file delivery
- Batch operations for bulk processing

Data Consistency:
----------------
- Assignment trackers sync with submissions via Cloud Functions
- Quiz trackers update on submission completion
- Material trackers create on material creation
- All operations are transactional


================================================================================
END OF README
================================================================================

Last Updated: December 8, 2025
Version: 1.0.0
Project Status: Production Ready ✅

Thank you for evaluating our E-Learning Management System!
We hope you find the features comprehensive and the implementation solid.

For detailed technical documentation, please refer to:
- README_FULL.md (comprehensive documentation)
- docs/ folder (feature-specific guides)

================================================================================
