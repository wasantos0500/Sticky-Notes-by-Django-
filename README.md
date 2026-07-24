# Sticky-Notes-by-Django-
Sticky Notes web application created using Django

## Manual Testing Report

The Sticky Notes application was manually tested after the implementation of all CRUD functionality to ensure that the application behaves as expected from a user's perspective. The following test cases were performed successfully.

| Test Case | Test Procedure | Expected Result | Status |
|-----------|----------------|-----------------|:------:|
| Homepage Loads | Launch the development server and navigate to the home page. | Homepage loads successfully and displays all existing sticky notes. | ✅ Pass |
| Create Sticky Note | Click **Create New Note**, enter a title and content, then save the note. | The new sticky note is saved and displayed on the homepage. | ✅ Pass |
| Update Sticky Note | Select an existing note, click **Edit**, modify the title and/or content, and save the changes. | The updated information is displayed correctly on the homepage. | ✅ Pass |
| Delete Sticky Note | Select an existing note, click **Delete**, and confirm the deletion. | The selected sticky note is removed from the application. | ✅ Pass |
| Empty Title Validation | Attempt to create a note without entering a title. | The form displays a validation error and prevents submission. | ✅ Pass |
| Invalid URL | Navigate to a URL that does not exist (e.g. `/invalid-url/`). | Django displays a 404 (Page Not Found) error page without crashing the application. | ✅ Pass |
| Multiple Notes | Create several sticky notes consecutively. | All notes are displayed correctly and remain accessible. | ✅ Pass |
| CSS Styling | Navigate through all pages of the application. | CSS styling is applied consistently and all buttons, forms and notes are displayed correctly. | ✅ Pass |

### Manual Testing Summary

The Sticky Notes application was manually tested to verify that all core functionality operates correctly. CRUD operations (Create, Read, Update and Delete) were successfully completed without errors. Form validation correctly prevented invalid submissions, invalid URLs returned the expected 404 response, and the application's styling remained consistent throughout all pages. No functional issues or unexpected behaviour were identified during manual testing.
