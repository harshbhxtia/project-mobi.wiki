### Overview

This page details the workflow for integrating Firebase authentication with Django's token-based authentication system in our application. The process ensures secure and efficient user management and API access control.

### Workflow Steps

#### 1. **User Registration/Login via Firebase**

- Users register or log in through the React Native frontend using Firebase.
- Upon successful authentication, Firebase returns a unique token for the user.

#### 2. **Verify Firebase Token & Create Django User**

- The frontend sends the received Firebase token to the Django backend.
- The backend verifies the token to confirm its authenticity.
- After verification, the backend extracts the user's details from the token.
- Django checks if the user already exists in the database; if not, a new `User` record is created.

#### 3. **Create/Retrieve Django Auth Token**

- Django generates a unique authentication token for the user.
- This token is either newly created or retrieved if it already exists for the user.
- The Django token is then sent back to the frontend.

#### 4. **Frontend Stores Django Token**

- The frontend securely stores the Django token (typically in local storage).
- This token is used for all subsequent API requests to the Django backend.

#### 5. **Using the Django Token for API Requests**

- For every API request to the backend, the frontend includes the Django token in the HTTP `Authorization` header.
- Django uses this token to authenticate and authorize the API requests.

### Implementation Details

- **Backend Verification and Token Handling**: Django verifies the Firebase token and handles the Django token creation/retrieval in a dedicated view.
- **Frontend Token Management**: The frontend is responsible for storing and attaching the Django token to each API request.

### Security Considerations

- Secure handling and storage of authentication tokens are paramount.
- The frontend should implement mechanisms for token renewal and expiration handling if needed.
- The backend must validate tokens and manage user sessions securely.

### User Experience

- The integration aims to provide a seamless authentication experience for users.
- Users interact with Firebase for login/register functions, while Django manages API access.

---

### Conclusion

This workflow allows us to utilize Firebase's robust user authentication mechanism while leveraging Django's token system for secure API access. It ensures a cohesive and secure user authentication experience across our application.
