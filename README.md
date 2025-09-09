# Nimap-Infotech-Assessment-Task-Manual-Testing-
Comprehensive manual testing report for a web application covering Sign Up, Login, Forgot Password, and OTP modules. Includes detailed test cases, field validations, and identified potential bugs in a structured, HR-friendly format. Demonstrates systematic QA approach and professional documentation ready for GitHub submission.

🧪 Manual Testing Report
Project URL: https://testffc.nimapinfotech.com/
This report contains test cases, field validations, and potential bugs for the following modules:
1) Sign Up
2) Forgot Password
3) Sign in with OTP
4) Login

1️⃣ Sign Up Module
Test Case   	Description	                                Expected Result	               Status / Notes
✅ TC01	      Sign up with valid details	                User registers successfully	     ✅
✅ TC02	      Confirmation email after sign up	          Email received	                 ✅
⚠️ TC03	      Sign up with already registered email	      Error: “Email already exists”	   ⚠️ Possible bug
✅ TC04	      Submit form with missing mandatory fields	  Validation messages appear	     ✅

Field Validations:

->  Email: Must be valid format, unique

->  Password: Min 8 characters, includes uppercase, number, special character

->  Confirm Password: Must match password

->  Mobile Number: Numeric, valid length (10 digits)

Potential Bugs:

-> Duplicate emails allowed

-> Weak passwords accepted

2️⃣ Forgot Password Module
Test Case	 Description	                        Expected Result	          Status / Notes
✅ TC01	   Enter registered email for reset   	Password reset link sent	  ✅
✅ TC02	   Click reset link within valid time	  User can reset password	    ✅
✅ TC03    Enter unregistered email	            Error: “Email not found”	  ✅
✅ TC04	   Use expired reset link	              Access denied               ✅

Field Validations:

-> Email: Must be valid and registered

Potential Bugs:

-> Reset link not expiring

-> Email not sent after request

3️⃣ Sign in with OTP Module
Test Case	       Description	                          Expected Result	     Status / Notes
✅ TC01        	 Enter registered email/mobile for OTP	OTP received	         ✅
✅ TC02	         Enter correct OTP	                    Login successful	     ✅
✅ TC03	         Enter wrong OTP	                      Login denied	         ✅
✅ TC04	         Use expired OTP	                      Prompt for new OTP	   ✅

Field Validations:

-> Email/Mobile: Valid format, registered

-> OTP: Numeric, 6 digits, expires after set time

Potential Bugs:

-> OTP not received

-> OTP input not accepting numbers

-> Expired OTP still works

4️⃣ Login Module
Test Case	 Description	                    Expected Result	             Status / Notes
✅ TC01	   Login with valid credentials	    User logged in	               ✅
✅ TC02	   “Remember Me” option	            User stays logged in	         ✅
✅ TC03   Login with invalid credentials	  Error: “Invalid credentials”	 ✅
⚠️ TC04	   Multiple failed login attempts	  Account gets locked	           ⚠️ Possible bug

Field Validations:

-> Email/Username: Valid format, registered

-> Password: Must match registered password, masked

Potential Bugs:

-> Login succeeds with wrong credentials

-> Account lockout not working

💡 Tips – My Testing Approach

1) Start with Positive Scenarios : Ensure the main functionality works as expected.

2) Check Negative Scenarios : Test edge cases, invalid inputs, and error handling.

3) Field Validations : Verify input types, formats, required fields, and constraints.

4) Observe System Behavior : Note if error messages are clear and accurate.

5) Report Potential Bugs Clearly : Mention the bug, its impact, and steps to reproduce if possible.

6) Organize in Tables : Makes the report professional, easy to read, and GitHub-friendly.
