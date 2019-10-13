This section describes each step of the authentication flow in detail.

## Consumer application

The consumer application is the software that is being developed that requires authentication to be provided by Authwave. This could be any server-side web application.

For a consumer application to be able to communicate with Authwave, it needs to be configured within the Authwave host (typically www.authwave.com, unless [[self-hosting Authwave]]).

From the Authwave host configuration, you will be provided with:

1. Application ID - this is chosen by the administrator as a name for the consumer application that is unique to the Authwave host.
2. Redirect URIs - a pre-configured list of URIs of the consumer application to use for login success, or login cancellation.
3. Application key - a randomly generated set of alphanumeric characters, unique to the application.
4. Shared key - a randomly generated set of alphanumeric characters, unique to the administrator's organisation.

Authwave then needs to be installed on the server. For PHP applications this is done by [[installing using Composer]]. In the future, [[other languages]] are planned to be officially supported.

### Authentication action

When the consumer application is ready to authenticate a user, a new instance of the Authwave Client must be instantiated:

```php
$authwave = new \Authwave\Client("your-app-id");
```

The action that triggers authentication depends on what application is being developed, but it usually consists of submitting a form or following a link.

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
+ Identification choice - the user can choose between "magic link", "password", "token" or "third party" identification methods.
+ Password - if the "password" option is chosen, the user picks a secret password here.
+ Token - if the "token" option is chosen, the user will be instructed to set up their physical security token in the next screen.
+ Third party - if the "third party" option is chosen, the user picks their OAuth provider here (e.g. Google, Twitter, Facebook, Github, etc.).
+ Extra fields, configured by the administrator - optional fields can be chosen to display when configuring the application in the Authwave host. These fields' data are then available on the `$authwave` object within the consumer application.