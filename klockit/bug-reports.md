# Klockit – Bug Reports

13 defects from 2 test executions (KIT1-22 signup, KIT1-47 add employee). Each one is linked in Jira to the test that failed.

| # | Key | Area | Defect |
| --- | --- | --- | --- |
| 1 | KIT1-28 | Signup | A second account is created with an email that is already registered |
| 2 | KIT1-32 | Signup | A wrong password returns the error "user already exists" |
| 3 | KIT1-30 | Signup | Error messages show only on the Email field |
| 4 | KIT1-31 | Signup | Weak passwords of 6+ characters are accepted |
| 5 | KIT1-33 | Signup | There is no Confirm Password field |
| 6 | KIT1-24 | Signup | Password field has no show/hide (eye) toggle |
| 7 | KIT1-26 | Signup | No confirmation email after signup |
| 8 | KIT1-53 | Login | No forgot password option on the login page |
| 9 | KIT1-48 | Add employee | An employee can be saved with Role empty |
| 10 | KIT1-49 | Add employee | An employee can be saved with no Hourly Rate |
| 11 | KIT1-50 | Add employee | Hourly Rate accepts 0 |
| 12 | KIT1-50 | Add employee | New employee form opens pre-filled with the last employee's details |
| 13 | KIT1-51 | Add employee | Form closes with no message that nothing was saved |

## 1. A second account is created with an email that is already registered

**Jira:** KIT1-28 · **Failed test:** KIT1-12 · **Area:** Signup · **Environment:** Klockit web portal, desktop browser

**Steps to reproduce**

1. Open the web portal and click Sign Up
2. Organisation name: Acme Limited
3. Email: an already registered address (admin@acmelimited.com)
4. Password: Admin@12345
5. Click Create Workspace

**Expected:** An error says the email is already registered or in use; no new account is created.

**Actual:** No error appears and a new account is created with the already registered email.

## 2. A wrong password returns the error "user already exists"

**Jira:** KIT1-32 · **Failed test:** KIT1-12 · **Area:** Signup · **Environment:** Klockit web portal, desktop browser

**Steps to reproduce**

1. Open the web portal and click Create Workspace
2. Enter the email of an already registered account
3. Enter a wrong password similar to the correct one
4. Submit

**Expected:** A clear, accurate error message.

**Actual:** The error message says the user already exists.

## 3. Error messages show only on the Email field

**Jira:** KIT1-30 · **Failed test:** KIT1-13 · **Area:** Signup · **Environment:** Klockit web portal, desktop browser

**Steps to reproduce**

1. Open the web portal and click Create Workspace
2. Leave all fields empty
3. Click Create Workspace

**Expected:** The form does not submit and every required field shows an error.

**Actual:** Only the Email field shows an error; the other empty fields show none.

## 4. Weak passwords of 6+ characters are accepted

**Jira:** KIT1-31 · **Failed test:** KIT1-16 · **Area:** Signup · **Environment:** Klockit web portal, desktop browser

**Steps to reproduce**

1. Open the web portal and click Create Workspace
2. Fill in a valid organisation name and email
3. Enter a weak password
4. Submit

**Expected:** Weak passwords are rejected with a strength rule (mixed characters).

**Actual:** Any password of 6 or more characters is accepted without mixed characters, and the form submits.

## 5. There is no Confirm Password field

**Jira:** KIT1-33 · **Failed test:** KIT1-17 · **Area:** Signup · **Environment:** Klockit web portal, desktop browser

**Steps to reproduce**

1. Open the signup form
2. Enter name, email and a password
3. Try to enter a different password in Confirm Password

**Expected:** A Confirm Password field exists and mismatches are rejected.

**Actual:** There is no Confirm Password field, so mismatched passwords cannot be caught.

## 6. Password field has no show/hide (eye) toggle

**Jira:** KIT1-24 · **Failed test:** KIT1-11 · **Area:** Signup · **Environment:** Klockit web portal, desktop browser

**Steps to reproduce**

1. Open the signup form
2. Enter a password (Admin@12345)

**Expected:** The password is hidden, with an eye icon to show or hide it.

**Actual:** The password is hidden but there is no eye icon.

## 7. No confirmation email after signup

**Jira:** KIT1-26 · **Failed test:** KIT1-11 · **Area:** Signup · **Environment:** Klockit web portal, desktop browser

**Steps to reproduce**

1. Sign up with valid details and a currency
2. Click Create Workspace
3. Check the registered inbox

**Expected:** A confirmation or welcome email arrives from Klockit.

**Actual:** No confirmation or welcome email is received.

## 8. No forgot password option on the login page

**Jira:** KIT1-53 · **Failed test:** KIT1-52 · **Area:** Login · **Environment:** Klockit web portal, desktop browser

**Steps to reproduce**

1. Open https://klockit.pages.dev/
2. Look for a forgot password option

**Expected:** A Forgot Password or Reset Password link is visible.

**Actual:** There is no Forgot Password or Reset Password link.

## 9. An employee can be saved with Role empty

**Jira:** KIT1-48 · **Failed test:** KIT1-38 · **Area:** Add employee · **Environment:** Klockit web portal, desktop browser

**Steps to reproduce**

1. Click Add Employee
2. Full Name: John Doe; leave Role empty; Hourly Rate: 20
3. Click Generate Login Code

**Expected:** The form does not submit; an error says Role is required.

**Actual:** The form submits with no error and the employee is created without a role.

## 10. An employee can be saved with no Hourly Rate

**Jira:** KIT1-49 · **Failed test:** KIT1-39 · **Area:** Add employee · **Environment:** Klockit web portal, desktop browser

**Steps to reproduce**

1. Click Add Employee
2. Full Name: John Doe; Role: Crew; leave Hourly Rate empty
3. Click Generate Login Code

**Expected:** The form does not submit; an error says Hourly Rate is required.

**Actual:** The form submits with no error and the employee is added without an hourly rate.

## 11. Hourly Rate accepts 0

**Jira:** KIT1-50 · **Failed test:** KIT1-40 · **Area:** Add employee · **Environment:** Klockit web portal, desktop browser

**Steps to reproduce**

1. Click Add Employee
2. Full Name: John Doe; Role: Crew; Hourly Rate: 0
3. Click Generate Login Code

**Expected:** The form does not submit; an error says the rate must be a positive number.

**Actual:** The form submits and the employee is saved with a rate of 0. No error appears.

## 12. New employee form opens pre-filled with the last employee's details

**Jira:** KIT1-50 · **Failed test:** KIT1-40 · **Area:** Add employee · **Environment:** Klockit web portal, desktop browser

**Steps to reproduce**

1. Add an employee
2. Click Add Employee again

**Expected:** The form opens empty or with faint placeholders.

**Actual:** The form opens pre-filled with the last employee's details.

## 13. Form closes with no message that nothing was saved

**Jira:** KIT1-51 · **Failed test:** KIT1-42 · **Area:** Add employee · **Environment:** Klockit web portal, desktop browser

**Steps to reproduce**

1. Click Add Employee
2. Enter John Doe, Crew, 20
3. Click the X at the top right

**Expected:** The modal closes and tells the admin no employee was added.

**Actual:** The modal closes with no message.
