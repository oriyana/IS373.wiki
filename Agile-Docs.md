# Agile Notes

## 1
# Epic: User Authentication System (Login and Registration)

### Objective:
Build a secure and functional user authentication system that allows users to register, verify their account, and log in to the platform, while ensuring database integrity and secure data handling.

---

## Stories:

### Story 1: **User Registration**

**As a user, I want to register an account with my email and password so that I can create a unique account and access the platform.**

#### Acceptance Criteria:

1. **Email Input Validation**:
   - The system must accept only valid email formats.
   - Invalid email addresses should trigger error messages (e.g., "Please enter a valid email address.").
   - **Quantifiable:** 95%+ accuracy for detecting invalid emails.

2. **Password Requirements**:
   - Password must be at least 8 characters long.
   - Must include at least one uppercase letter, one number, and one special character.
   - **Quantifiable:** 100% compliance with password policy.

3. **Database Interaction**:
   - Ensure that a unique user record is created in the database for each registration.
   - If the email is already taken, return an error (e.g., "This email is already registered.").
   - **Quantifiable:** Unique email enforced at database level (no duplicates).

4. **Success Notification**:
   - After successful registration, display a confirmation message (e.g., "Registration successful. Please check your email to verify your account.").
   - **Quantifiable:** Email verification link sent within 2 seconds of registration.

5. **Email Verification**:
   - System should send a verification email with a unique link. The link must expire after 24 hours.
   - **Quantifiable:** 99%+ success rate of email delivery.

---

### Story 2: **User Login**

**As Joey, I want to log in to my account using my registered email and password so that I can access the system securely.**

#### Acceptance Criteria:

1. **Login Validation**:
   - Email and password must be validated against the database.
   - If incorrect credentials are entered, display an error (e.g., "Invalid login credentials.").
   - **Quantifiable:** 99%+ match rate for correct credentials.

2. **Password Encryption**:
   - Ensure that all passwords are stored as hashed and salted values in the database.
   - **Quantifiable:** 100% of passwords stored encrypted.

3. **Session Handling**:
   - Upon successful login, create a session token (JWT) valid for 1 hour.
   - If "Remember me" is selected, extend the session validity to 7 days.
   - **Quantifiable:** 95%+ session stability without invalid tokens.

4. **Rate Limiting**:
   - Lock the account after 5 failed login attempts within a 10-minute period.
   - Account unlock link is sent via email.
   - **Quantifiable:** 100% compliance with the lockout policy.

5. **Database Interaction**:
   - User credentials should be retrieved securely from the database, with no plaintext passwords.
   - **Quantifiable:** Zero incidents of plaintext password storage.

---

### Story 3: **Password Reset**

**As a user, I want to reset my password if I forget it so that I can regain access to my account without contacting support.**

#### Acceptance Criteria:

1. **Forgot Password Link**:
   - Display a "Forgot password?" link that redirects to a password reset request page.
   - **Quantifiable:** 100% visibility and function of the link.

2. **Email Verification for Reset**:
   - Users must enter their registered email to receive a password reset link.
   - **Quantifiable:** 99%+ success rate of password reset emails.

3. **Reset Link Expiration**:
   - Password reset link should expire after 1 hour.
   - **Quantifiable:** Expiration mechanism should work 100% of the time.

4. **Password Reset Page**:
   - Users should be able to create a new password following the password policy (min. 8 characters, special characters, etc.).
   - **Quantifiable:** 100% compliance with the password policy during reset.

---
## Initiative:  
This epic is part of a larger initiative to provide secure user management features, including login, registration, and password management, to enhance the user experience and platform security.
---



# 2
## Epic: User Authentication and Profile Access System

### Objective:
Design a comprehensive and secure authentication system that not only supports user registration and login but also provides additional security features like social login, two-factor authentication (2FA), and session tracking to enhance user experience and platform security.

---

## Stories:

### Story 1: **Social Media Account Registration**

**Joey want to register using his social media accounts (e.g., Google, Facebook) so that he can quickly create an account without filling out registration forms.**

#### Acceptance Criteria:

1. **Social Media Integration**:
   - The system should allow users to register using their Google and Facebook accounts.
   - If a user’s social account is already linked to an existing platform account, display an error message (e.g., "This social account is already associated with another account.").
   - **Quantifiable:** 95% success rate in linking social accounts.

2. **Data Privacy Compliance**:
   - Only the user’s name, email, and profile picture should be retrieved from the social account.
   - **Quantifiable:** 100% compliance with privacy policy, no additional data stored without consent.

3. **Unique Account Creation**:
   - Ensure the email obtained from the social media account is unique in the platform database.
   - If the email is already in use, provide options to log in or reset the password.
   - **Quantifiable:** Zero duplication of emails from social registration.

4. **Success Notification**:
   - Display a welcome message and redirect the user to their dashboard upon successful registration.
   - **Quantifiable:** 100% successful redirection and messaging post-registration.

---

### Story 2: **Two-Factor Authentication (2FA) Setup**

**Joey wants to set up two-factor authentication (2FA) so that his account remains secure even if his password is compromised.**

#### Acceptance Criteria:

1. **2FA Setup Flow**:
   - Provide an option for users to enable 2FA using a third-party app (e.g., Google Authenticator).
   - A QR code should be displayed for easy setup.
   - **Quantifiable:** 100% visibility of QR code and setup instructions when enabling 2FA.

2. **Code Verification**:
   - Users must verify the code generated by their 2FA app to complete the setup process.
   - If an incorrect code is entered, display an error message (e.g., "Invalid code, please try again.").
   - **Quantifiable:** 98% success rate in code verification for correct entries.

3. **Recovery Options**:
   - Offer backup codes to the user upon 2FA setup completion, which they can use if they lose access to their 2FA app.
   - **Quantifiable:** 100% availability of backup codes after successful setup.

4. **Login with 2FA**:
   - During login, if 2FA is enabled, prompt users to enter the code from their authentication app.
   - **Quantifiable:** 99% success rate for 2FA prompts during login.

---

### Story 3: **Session Tracking and Management**

**Joey wants to view and manage my active sessions so that he can log out from devices he no longer uses or recognizes.**

#### Acceptance Criteria:

1. **Session Overview Page**:
   - Provide a "Manage Sessions" page where users can see all their active sessions, including information such as device type, location (IP-based), and login timestamp.
   - **Quantifiable:** 100% availability and visibility of active sessions on the platform.

2. **Session Termination**:
   - Allow users to manually log out from individual sessions listed on the "Manage Sessions" page.
   - Confirm action with a prompt (e.g., "Are you sure you want to log out of this device?").
   - **Quantifiable:** 95%+ successful session termination rate upon user action.

3. **Session Expiry and Auto-Logout**:
   - Sessions should automatically expire after a defined period of inactivity (e.g., 24 hours for standard sessions and 7 days for "Remember me" sessions).
   - **Quantifiable:** 100% compliance with session expiry rules.

4. **Email Notification for New Devices**:
   - If a new device is detected, the user should receive an email notification with details (e.g., "New login detected from Chrome on Windows.").
   - **Quantifiable:** 98% delivery rate for device login notifications.

---

---

## Initiative:  
This epic is part of an initiative to provide a flexible, secure, and user-friendly authentication system that includes various registration methods, security enhancements like 2FA, and session management to improve overall platform integrity and user control.

---



## 3