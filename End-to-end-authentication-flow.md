This section describes each step of the authentication flow in detail. All code examples are referencing the **PHP implementation** of the client library.

## Consumer application

The consumer application is the software that is being developed that requires authentication to be provided by Authwave. This could be any server-side web application such as a blog, e-commerce website, email service, etc.

For a consumer application to be able to communicate with Authwave, it needs to be configured within the Authwave host (typically www.authwave.com, unless [[self-hosting Authwave]]).

From the Authwave host configuration, you will create an `Application` with at least one `Deployment`. A Deployment is required for each host that will be service a consumer application. Your application in production, any staging varieties and a local development copy are all separate Deployments.

Each deployment is configured to have its own:

1. Client key - a randomly generated set of alphanumeric characters, unique to the application.
2. Client host - the hostname where the consumer application is hosted from.
3. Login host - the hostname where the Authwave provider is hosted.

Typically the login host will be the client host prefixed with `account.`. For example, a website with client host of `www.example.com` could have a login host of `account.example.com`, but this can be configured to however the developer chooses.

Authwave then needs to be installed on the server. For PHP applications this is done by [[installing using Composer]]. In the future, [[other languages]] are planned to be officially supported.

### Authentication action

When the consumer application is ready to authenticate a user, a new instance of the Authwave Client must be instantiated:

```php
$authwave = new \Authwave\Authenticator("your-client-key", $currentUriPath, "account.example.com");
```

The first parameter is the Application Deployment's client key. The second parameter is the current URI's path. In PHP, this can usually be obtained with `$_SERVER["REQUEST_URI"]`. The third parameter is the hostname of where the provider is hosted.

By default, PHP has global access to session variables and response headers. In languages that do not have global access to these, or in PHP frameworks that encapsulate that functionality, it is required to pass more parameters to the `Authenticator`: a fourth parameter of a session handler and a fifth parameter of a redirect handler.

Constructing the `Authenticator` object firstly sets all properties on the object, then calls the `completeAuth()` function which will handle any authentication flow that is currently in progress. More on this later.

Once the `Authenticator` object is constructed, we can call `$authwave->isLoggedIn()` to obtain a boolean indicating whether there is currently an authenticated user on the session.

The `login()` function
----------------------

The action that triggers authentication depends on what application is being developed, but it usually consists of submitting a form or following a link.

Once the consumer application reacts to the user action, we can simply call the `login()` function to begin the Authentication flow. This is the only action the consumer application needs to make, as the rest is handled on the Authwave server.

```php
if($userRequestedLogin) {
$authwave->login();
}
```

The `$authwave` object can be used to obtain the full link required to follow, which can be set to a link's `href` attribute:

```php
$href = $authwave->getRedirectLink();
```

Alternatively, we can redirect the user's browser directly by calling the redirect function:

```php
$authwave->redirect();
```

The URI that is used by the above two functions requires all necessary information for the Authwave Provider to handle Authentication. Once Authentication is complete, the user's browser will be redirected to your application's pre-configured redirect URI.

## Provider application

When the user is redirected to the Authwave Provider, they are instantly greeted with a simple and recognisable login form, branded with the consumer application's colours and logo.

The user can choose to sign in with their existing details or create a new account. Whatever they choose, when they are successfully authenticated and return to the consumer application, the details will be available on the `$authwave` object.

### Create account action

When the user chooses "Create account", they are presented with a recognisable and simple sign up form that contains the following fields:

+ Email address - this is a mandatory field, used as the primary identification method.
+ Mobile number - this is an optional field, used as an account recovery mechanism. Unless configured, this field is not available to the consumer application.
+ Identification choice - the user can choose between "magic link", "password", "token" or "third party" identification methods.
+ Password - if the "password" option is chosen, the user picks a secret password here.
+ Token - if the "token" option is chosen, the user will be instructed to set up their physical security token in the next screen.
+ Third party - if the "third party" option is chosen, the user picks their OAuth provider here (e.g. Google, Twitter, Facebook, Github, etc.).
+ Extra fields, configured by the administrator - optional fields can be chosen to display when configuring the application in the Authwave host. These fields' data are then available on the `$authwave` object within the consumer application.

After submitting the above details, the email address provided will require confirmation by following a link sent to it. This can be done on any device.

If the user has chosen "token" identification, the instructions for setting up a physical security token are displayed at this point.

If the user has chosen "third party" identification, the buttons for authenticating via a set of OAuth providers are available at this point.

The user can not progress back to the application until their email is confirmed, and any identification methods have been completed.

#### Using an already-registered email address

If the user attempts to create an account with an email address that is already used to identify a user, this will be made clear **via email** to the user, which prevents any information disclosure as to whether the email address has been used for the service in the past.

All attempts to add extra identification methods to an account require confirmation via email.

### Sign in action

Existing users can sign in by typing their email address in the main text box and pressing "next". On the next screen, they are asked for their identification method (either magic link, password, token or other). If the user had previously stated that their account should use a magic link, the email will already have been sent out at this point.

If the user attempts to sign in to an account that hasn't been created yet, all authentication methods will display failure messages. For example, if the user attempts to sign in using a password, the message "Your password doesn't match for the account you@domain.com". If the user chooses to sign in using the magic link, this is a valid path and following the magic link will redirect the user to the sign up form.

### Cancelling authentication

A user can cancel the authentication flow at any time by using the standard browser controls. This means either clicking the back button, or closing the tab, whichever is appropriate. It is the choice of the consumer application whether or not to open the authentication in a new tab.

### Successful authentication

Once a user has completed signing up a new account or signing into their existing account, the user's browser is redirected back to the preconfigured success URI within the consumer application, and the user's details are exposed via the `$authwave` object:

```php
$authwave = new \Authwave\Client("your-app-id");
$id = $authwave->getId();
$email = $authwave->getEmail();

// Plus, any extra fields that have been configured in the Authwave host:
$shippingAddress = $authwave->getField("address");
$telephone = $authwave->getField("telephone");
```

When storing user information in the consumer application, it is important to **use the ID to identify the user, rather than the email address**, because the user can change their email address at any time.

## Account settings

It is important to give the user the ability to edit their account settings in case they wish to update their email address, password, identification mechanism, or any other fields that have been configured by the consumer application.

This is done in a similar way to initialising the authentication flow:

```php
$authwave = new \Authwave\Client("your-app-id");
$href = $authwave->getSettingsHref();
// or redirect in-place:
$authwave->settingsRedirect();
```