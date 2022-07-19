# User Stories

## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
        * There should be a styled form allowing me to input my email, name, username, and password.
        * The website should log me in upon successful registration.
    * When I enter invalid data on the sign-up form:
        * The website should inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try resubmit valid inputs without retyping them for convenience.

Acceptance Criteria:
* Upon clicking the "Sign Up" button, the user should be redirected to the sign up page.
    * The sign-up form should only appear and be accessible to users not currently logged in.
* If the form is submitted with invalid data, the form should re-render with error messages.
* There should be a "Log in" Navlink under the form that redirects the user to the Log in page.
* The website should log the user in after successfully submitting a sign up form, and redirect them to their personal feed.