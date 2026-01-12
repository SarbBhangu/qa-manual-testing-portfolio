# Bug Reports – Mozilla Website

---

## BUG-001

- **Title:** Newsletter validation error message is not accessible to screen readers  
- **Environment:** Chrome / Windows 10  
- **Severity:** Medium  
- **Priority:** Medium  

### Description
When submitting the newsletter sign-up form with an invalid email address, a validation error message appears visually but may not be announced to screen reader users.

### Steps to Reproduce
1. Navigate to https://www.mozilla.org/en-US/  
2. Scroll to the newsletter sign-up section  
3. Enter an invalid email address (e.g., `abc`)  
4. Submit the form  

### Expected Result
The validation error message should be announced to screen readers and associated with the input field using proper accessibility attributes.

### Actual Result
The error message appears visually, but accessibility feedback for screen readers is unclear or missing.

### Notes
This may impact users relying on assistive technologies.

---

## BUG-002

- **Title:** Footer links appear tightly spaced on smaller screen sizes  
- **Environment:** Mobile view (Chrome DevTools – iPhone 12)  
- **Severity:** Low  
- **Priority:** Low  

### Description
When viewing the Mozilla homepage on smaller screen sizes, footer links appear closely spaced, increasing the risk of accidental taps.

### Steps to Reproduce
1. Open https://www.mozilla.org/en-US/  
2. Open browser developer tools  
3. Switch to mobile view (e.g., iPhone 12)  
4. Scroll to the footer  

### Expected Result
Footer links should have sufficient spacing to allow easy tapping on mobile devices.

### Actual Result
Footer links appear closely grouped, which may reduce usability on touch devices.

### Notes
This is a usability concern rather than a functional failure.

---

## BUG-003

- **Title:** Firefox CTA text does not clearly indicate next user action  
- **Environment:** Desktop browser  
- **Severity:** Low  
- **Priority:** Low  

### Description
The primary Firefox CTA button does not clearly describe what will happen after clicking (download vs. information page).

### Steps to Reproduce
1. Navigate to https://www.mozilla.org/en-US/  
2. Locate the primary Firefox CTA button  
3. Observe button text  

### Expected Result
CTA text should clearly indicate whether the user will download Firefox or be taken to an information page.

### Actual Result
CTA text is generic and may not clearly communicate the next step.

### Notes
Improving CTA clarity may enhance user experience.
