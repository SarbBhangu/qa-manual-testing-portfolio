# Manual Test Cases – Mozilla Website

**Website Under Test (WUT):** https://www.mozilla.org/en-US/  
**Testing Type:** Manual (Black-box testing)

---

## Test Case Format

- **TC ID:**  
- **Title:**  
- **Preconditions:**  
- **Steps:**  
- **Expected Result:**  
- **Actual Result:**  
- **Priority:**  

---

## Test Cases

### TC-001
- **TC ID:** TC-001  
- **Title:** Mozilla homepage loads successfully  
- **Preconditions:** Internet connection available  
- **Steps:**  
  1. Open a web browser  
  2. Navigate to https://www.mozilla.org/en-US/  
- **Expected Result:** The homepage loads without errors and main content is visible  
- **Actual Result:** Pass – Homepage loaded successfully with no errors and main content displayed correctly
- **Priority:** High  

---

### TC-002
- **TC ID:** TC-002  
- **Title:** Navbar is visible and displays primary navigation items  
- **Preconditions:** Homepage is loaded  
- **Steps:**  
  1. Observe the top navigation bar  
  2. Verify navigation items are visible and readable  
- **Expected Result:** Navbar is displayed correctly and navigation items are clickable  
- **Actual Result:** Pass – Navigation bar is visible, readable, and navigation links work as expected 
- **Priority:** High  

---

### TC-003
- **TC ID:** TC-003  
- **Title:** Firefox CTA button redirects to Firefox download page  
- **Preconditions:** Homepage is loaded  
- **Steps:**  
  1. Locate a “Download Firefox” or Firefox CTA button  
  2. Click the button  
- **Expected Result:** User is redirected to a Firefox download or information page  
- **Actual Result:** Pass – Firefox CTA redirected to the correct download page successfully 
- **Priority:** High  

---

### TC-004
- **TC ID:** TC-004  
- **Title:** Footer is visible and footer links work correctly  
- **Preconditions:** Homepage is loaded  
- **Steps:**  
  1. Scroll to the bottom of the page  
  2. Verify footer sections are visible  
  3. Click at least two footer links (e.g., Privacy, Cookies, Help)  
- **Expected Result:** Footer displays correctly and links navigate to the correct pages  
- **Actual Result:** Pass – Footer is visible and footer links navigate to the correct pages
- **Priority:** Medium  

---

### TC-005
- **TC ID:** TC-005  
- **Title:** Newsletter sign-up form validates invalid email input  
- **Preconditions:** Newsletter sign-up section is available  
- **Steps:**  
  1. Locate the newsletter sign-up form  
  2. Enter an invalid email (e.g., abc)  
  3. Submit the form  
- **Expected Result:** A validation error message is displayed and form submission is blocked  
- **Actual Result:** Pass – Validation message displayed for invalid email input and form submission was blocked 
- **Priority:** High  
