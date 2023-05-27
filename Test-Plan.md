# Test Plan for Association React Website

## Test Case 1: Home Page - YouTube Component
**Test ID:** TC001  
**Test Description:** Verify that the YouTube component is displayed on the home page.  
**Precondition:** The website is loaded successfully.

**Test Steps:**
1. Open the website's home page.
2. Verify if the YouTube video fetched from Firebase is displayed correctly.

**Test Data:** YouTube video link from Firebase  
**Expected Results:** The YouTube component should display the video fetched from Firebase.  
**Actual Results:** [Pass/Fail]

## Test Case 2: About Page - Content Display
**Test ID:** TC002  
**Test Description:** Verify that the about page displays the relevant content fetched from Firestore.  
**Precondition:** The website is loaded successfully.

**Test Steps:**
1. Navigate to the About page.
2. Verify if the content fetched from Firestore is displayed correctly.

**Test Data:** About page content from Firestore  
**Expected Results:** The about page should display the relevant content fetched from Firestore.  
**Actual Results:** [Pass/Fail]

## Test Case 3: Projects Page - Admin Data Edit
**Test ID:** TC003  
**Test Description:** Verify that the admin can edit data on the projects page.  
**Precondition:** The website is loaded successfully, and the user is logged in as an admin.

**Test Steps:**
1. Navigate to the Projects page.
2. Edit the existing project data fetched from Firestore.
3. Save the changes.

**Test Data:** Updated project details fetched from Firestore  
**Expected Results:** The edited project data should be saved successfully to Firestore.  
**Actual Results:** [Pass/Fail]

## Test Case 4: Projects Page - Admin Data Addition
**Test ID:** TC004  
**Test Description:** Verify that the admin can add new data on the projects page.  
**Precondition:** The website is loaded successfully, and the user is logged in as an admin.

**Test Steps:**
1. Navigate to the Projects page.
2. Add new project details.
3. Save the changes to Firestore.

**Test Data:** New project details to be added to Firestore  
**Expected Results:** The new project data should be added successfully to Firestore.  
**Actual Results:** [Pass/Fail]

## Test Case 5: Projects Page - Admin Data Deletion
**Test ID:** TC005  
**Test Description:** Verify that the admin can delete data on the projects page.  
**Precondition:** The website is loaded successfully, and the user is logged in as an admin.

**Test Steps:**
1. Navigate to the Projects page.
2. Select a project to delete from Firestore.
3. Confirm the deletion.

**Test Data:** Project to be deleted from Firestore  
**Expected Results:** The selected project should be deleted successfully from Firestore.  
**Actual Results:** [Pass/Fail]

## Test Case 6: Events Page - Admin Data Edit
**Test ID:** TC006  
**Test Description:** Verify that the admin can edit data on the events page.  
**Precondition:** The website is loaded successfully, and the user is logged in as an admin.

**Test Steps:**
1. Navigate to the Events page.
2. Edit the existing event data fetched from Firestore.
3. Save the changes.

**Test Data:** Updated event details fetched from Firestore  
**Expected Results:** The edited event data should be saved successfully to Firestore.  
**Actual Results:** [Pass/Fail]

## Test Case 7: Events Page - Admin Data Addition
**Test ID:** TC007  
**Test Description:** Verify that the admin can add new data on the events page.  
**Precondition:** The website is loaded successfully, and the user is logged in as an admin.

**Test Steps:**
1. Navigate to the Events page.
2. Add new event details.
3. Save the changes to Firestore.

**Test Data:** New event details to be added to Firestore  
**Expected Results:** The new event data should be added successfully to Firestore.  
**Actual Results:** [Pass/Fail]

## Test Case 8: Events Page - Admin Data Deletion
**Test ID:** TC008  
**Test Description:** Verify that the admin can delete data on the events page.  
**Precondition:** The website is loaded successfully, and the user is logged in as an admin.

**Test Steps:**
1. Navigate to the Events page.
2. Select an event to delete from Firestore.
3. Confirm the deletion.

**Test Data:** Event to be deleted from Firestore  
**Expected Results:** The selected event should be deleted successfully from Firestore.  
**Actual Results:** [Pass/Fail]

## Test Case 9: Donations Page - 3rd Party Integration
**Test ID:** TC009  
**Test Description:** Verify that the donations page integrates with the 3rd party service correctly.  
**Precondition:** The website is loaded successfully.

**Test Steps:**
1. Navigate to the Donations page.
2. Initiate a donation transaction using the 3rd party service.
3. Complete the donation process.

**Test Data:** Donation details for 3rd party service  
**Expected Results:** The donation should be processed successfully through the 3rd party service.  
**Actual Results:** [Pass/Fail]

## Test Case 10: Admin Dashboard - Access and Functionality
**Test ID:** TC010  
**Test Description:** Verify that the admin can access the admin dashboard and perform necessary functions.  
**Precondition:** The website is loaded successfully, and the user is logged in as an admin.

**Test Steps:**
1. Navigate to the Admin Dashboard.
2. Check if the dashboard is accessible to the admin.
3. Perform various admin functions (e.g., edit data, add data, delete data) using data from Firestore and Firebase.

**Test Data:** N/A  
**Expected Results:** The admin should be able to access the dashboard and perform necessary functions successfully.  
**Actual Results:** [Pass/Fail]

Remember to update the actual results during the execution of the test cases. Additionally, adapt and extend the test cases based on your specific requirements and functionalities.
