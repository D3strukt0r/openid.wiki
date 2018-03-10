First of all, two packages are needed in your composer support project:
```bash
$ composer require league/oauth2-client orbitrondev/oauth2-orbitrondev
```

Then create the `login.php` file, which will be used to login and get the tokens (and save them)
```php
<?php

include_once 'vendor/autoload.php';
session_start();

$provider = new \OrbitronDev\OAuth2\Client\Provider\OrbitronDevProvider([
    'clientId'     => 'example',
    'clientSecret' => 'example',
    'redirectUri'  => 'https://www.example.com/login.php',
]);

if (!empty($_GET['error'])) {

    // Got an error, probably user denied access
    unset($_SESSION['oauth2state']);
    echo 'Got error: '.htmlspecialchars($_GET['error_description']).' ('.htmlspecialchars($_GET['error']).')';
    echo '<a href="login.php">Try again!</a>';
    exit;

// If we don't have an authorization code then get one
} elseif (!isset($_GET['code'])) {

    // Fetch the authorization URL from the provider; this returns the
    // urlAuthorize option and generates and applies any necessary parameters
    // (e.g. state).
    $authorizationUrl = $provider->getAuthorizationUrl([
        'scope' => 'user:id user:username',
    ]);

    // Get the state generated for you and store it to the session.
    $_SESSION['oauth2state'] = $provider->getState();

    // Redirect the user to the authorization URL.
    header('Location: '.$authorizationUrl);
    exit;

// Check given state against previously stored one to mitigate CSRF attack
} elseif (empty($_GET['state']) || ($_GET['state'] !== $_SESSION['oauth2state'])) {

    // State is invalid, possible CSRF attack in progress
    unset($_SESSION['oauth2state']);
    echo 'Invalid state';
    echo '<a href="login.php">Try again!</a>';
    exit;

} else {
    try {

        // Try to get an access token using the authorization code grant.
        $accessToken = $provider->getAccessToken('authorization_code', [
            'code' => $_GET['code'],
        ]);
        file_put_contents('data.txt', serialize($accessToken));

        header('Location: resource.php');
        exit;

    } catch (\League\OAuth2\Client\Provider\Exception\IdentityProviderException $e) {

        // Failed to get the access token or user details.
        exit($e->getMessage());
    }
}
```

And finally the `resource.php` file
```php
<?php

include_once 'vendor/autoload.php';

$provider = new \OrbitronDev\OAuth2\Client\Provider\OrbitronDevProvider([
    'clientId'     => 'example',
    'clientSecret' => 'example',
    'redirectUri'  => 'https://www.example.com/login.php',
]);

/** @var \League\OAuth2\Client\Token\AccessToken $accessToken */
$accessToken = unserialize(file_get_contents('data.txt'));

if ($accessToken->hasExpired()) {
    $accessToken = $provider->getAccessToken('refresh_token', [
        'refresh_token' => $accessToken->getRefreshToken()
    ]);

    // Purge old access token and store new access token to your data store.
    file_put_contents('data.txt', serialize($accessToken));
}

// We have an access token, which we may use in authenticated
// requests against the service provider's API.
echo '<pre>';
echo 'Token:         '.$accessToken->getToken()."\n";
echo 'Refresh token: '.$accessToken->getRefreshToken()."\n";
echo 'Expires at:    '.$accessToken->getExpires()."\n";
echo 'Token is '.($accessToken->hasExpired() ? 'expired' : 'not expired')."\n\n";

/** @var \OrbitronDev\OAuth2\Client\Provider\OrbitronDevResourceOwner $resourceOwner */
$resourceOwner = $provider->getResourceOwner($accessToken);
var_dump($resourceOwner->toArray());
echo '</pre>';
```