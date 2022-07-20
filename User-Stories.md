## Users
### Sign Up
* As an unregistered user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
        * There should be a styled form allowing me to input my email, name, username, and password.
        * The website should log me in upon successful registration.
    * When I enter invalid data on the sign-up form:
        * The website should inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try resubmit valid inputs conveniently.

Acceptance Criteria:
* Upon clicking the `Sign Up` button, the user should be redirected to the sign up page.
    * The sign-up form should only appear and be accessible to users not currently logged in.
* If the form is submitted with invalid data, the form should re-render with error messages.
* There should be a "Log in" Navlink under the form that redirects the user to the Log in page.
* The website should log the user in after successfully submitting a sign up form, and redirect them to their personal feed.


### Demo Login
* As an unregistered user, I would like to be able to log in as a guest to explore the website and all its functionality.
    * When I'm on the `/signup` or `/login` page:
        * I can click on a Demo User button to log me in as a guest user.
            * So that I can test the site's features and functionality without needing any credentials.

Acceptance Criteria:
* There should be a `Demo Log in` button accessible on the sign up and log in page.
* The website should log the user in as a default guest user, and redirect the user to its personal feed.

### Log Out
* As a logged-in user, I want to be able to log out via a log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to the home page.
            * So that I can easily log out and keep my information secure.

Acceptance Criteria:
* There should be a `Log Out` button on the home page or profile page.
* When users click the `Log Out` button, log the user out and redirect them to the home page.