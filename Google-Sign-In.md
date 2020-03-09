# [WIP]Google Sign-In

API : [https://developers.google.com/android/reference/com/google/android/gms/auth/api/signin/GoogleSignInAccount](https://developers.google.com/android/reference/com/google/android/gms/auth/api/signin/GoogleSignInAccount)

We can retrieve
* Name
* Given name
* Family Name
* Email => Can be change don't use it as identifier
* Id => This as identifier
* Photo

## [Authenticate with a backend server] (https://developers.google.com/identity/sign-in/android/backend-auth)

1. User sign in
2. Send user's ID token to the server with HTTPS
3. On the server, verify the integrity of the token => establish a session or create a new account
    1. Check the integrity of the ID Token