# User Roles & Permissions

## 1. User Roles

FitTrack has two authenticated user roles: User and Admin.

### User

- Manage personal profile information.
- View, search and filter the general exercise catalog.
- Create private exercises.
- View, update and delete personally created exercises.
- Create, view, update and delete personal workout plans.
- Record training sessions.
- View personal training history, records and progress.

### Admin

- Manage registered users.
- Block and unblock user accounts.
- View, create, update and delete exercises.
- Manage muscle groups.
- Access and manage users' workout plans for administrative purposes.
- Manage general website content through the headless CMS.
- Access the administrative dashboard.

Administrators do not use the application to record their own workouts.

## 2. Exercise Ownership

- General exercises are available to all authenticated users.
- Exercises created by regular users are private.
- Regular users can only modify or delete exercises they own.
- Administrators can manage all exercises.

## 3. Workout Privacy

- Regular users can only access and manage their own workout plans.
- Administrators have administrative access to workout plans.
- Access to personal data must be limited to legitimate administrative purposes.

## 4. Blocked Accounts

- Blocked users cannot log in.
- Existing authenticated sessions must no longer grant access after an account is blocked.
- Training data is preserved when an account is blocked.
- Administrators can unblock user accounts.

## 5. Authentication and Authorization

- Authentication is implemented using PHP sessions.
- Authorization is based on user roles and resource ownership.
- Permission checks must be performed on the server.
- Unauthenticated visitors can access registration, login and password recovery pages.
- Protected routes must reject unauthorized requests.