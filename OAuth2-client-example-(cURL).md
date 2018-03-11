First of all, no packages are needed in your project. Only cURL has to be available:

Then create the `login.php` file, which will be used to login and get the tokens (and save them)
```php
<?php

session_start();

$provider = [
    'clientId'                => 'example',
    'clientSecret'            => 'example',
    'redirectUri'             => 'https://www.example.com/login.php',
    'urlAuthorize'            => 'https://account.orbitrondev.org/oauth/authorize',
    'urlAccessToken'          => 'https://account.orbitrondev.org/oauth/token',
    'urlResourceOwnerDetails' => 'https://account.orbitrondev.org/oauth/resource',
    'scopes'                  => 'user:id user:username',
];

if (!empty($_GET['error'])) {

    // Got an error, probably user denied access
    unset($_SESSION['oauth2state']);
    echo 'Got error: '.htmlspecialchars($_GET['error_description']).' ('.htmlspecialchars($_GET['error']).')';
    echo '<a href="login.php">Try again!</a>';
    exit;

// If we don't have an authorization code then get one
} elseif (!isset($_GET['code'])) {

    // Get the state generated for you and store it to the session.
    $_SESSION['oauth2state'] = uniqid();

    // Fetch the authorization URL from the provider; this returns the
    // urlAuthorize option and generates and applies any necessary parameters
    // (e.g. state).
    $authorizationUrl = $provider['urlAuthorize'].'?'.http_build_query([
            'client_id'     => $provider['clientId'],
            'response_type' => 'code',
            'redirect_uri'  => $provider['redirectUri'],
            'state'         => $_SESSION['oauth2state'],
            'scope'         => $provider['scopes'],
        ]);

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
    // Try to get an access token using the authorization code grant.
    $ch = curl_init($provider['urlAccessToken']);
    curl_setopt($ch, CURLOPT_POST, 1);
    curl_setopt($ch, CURLOPT_POSTFIELDS, [
        'grant_type'    => 'authorization_code',
        'code'          => $_GET['code'],
        'client_id'     => $provider['clientId'],
        'client_secret' => $provider['clientSecret'],
        'redirect_uri'  => $provider['redirectUri'],
    ]);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $accessToken = json_decode(curl_exec($ch), true);
    curl_close($ch);

    if(array_key_exists('error', $accessToken)) {
        echo 'Got error: '.htmlspecialchars($accessToken['error_description']).' ('.htmlspecialchars($accessToken['error']).')';
        echo '<a href="login.php">Try again!</a>';
        exit;
    }

    $accessToken['expires'] = time() + $accessToken['expires_in'];
    file_put_contents('data.txt', json_encode($accessToken));

    header('Location: resource.php');
    exit;
}
```

And finally the `resource.php` file
```php
<?php

$provider = [
    'clientId'                => 'example',
    'clientSecret'            => 'example',
    'redirectUri'             => 'https://www.example.com/login.php',
    'urlAuthorize'            => 'https://account.orbitrondev.org/oauth/authorize',
    'urlAccessToken'          => 'https://account.orbitrondev.org/oauth/token',
    'urlResourceOwnerDetails' => 'https://account.orbitrondev.org/oauth/resource',
    'scopes'                  => 'user:id user:username',
];

$accessToken = json_decode(file_get_contents('data.txt'), true);

if ($accessToken['expires'] < time()) {
    $ch = curl_init($provider['urlAccessToken']);
    curl_setopt($ch, CURLOPT_POST, 1);
    curl_setopt($ch, CURLOPT_POSTFIELDS, [
        'grant_type'    => 'refresh_token',
        'refresh_token' => $accessToken['refresh_token'],
        'client_id'     => $provider['clientId'],
        'client_secret' => $provider['clientSecret'],
        'redirect_uri'  => $provider['redirectUri'],
    ]);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $accessToken = json_decode(curl_exec($ch), true);
    curl_close($ch);

    if(array_key_exists('error', $accessToken)) {
        echo 'Got error: '.htmlspecialchars($accessToken['error_description']).' ('.htmlspecialchars($accessToken['error']).')';
        echo '<a href="login.php">Try again!</a>';
        exit;
    }
    
    $accessToken['expires'] = time() + $accessToken['expires_in'];

    // Purge old access token and store new access token to your data store.
    file_put_contents('data.txt', json_encode($accessToken));
}

// We have an access token, which we may use in authenticated
// requests against the service provider's API.
echo '<pre>';
echo 'Token:         '.$accessToken['access_token']."\n";
echo 'Refresh token: '.$accessToken['refresh_token']."\n";
echo 'Expires at:    '.$accessToken['expires']."\n";
echo 'Token is '.($accessToken['expires'] < time() ? 'expired' : 'not expired')."\n\n";

$ch = curl_init($provider['urlResourceOwnerDetails']);
curl_setopt($ch, CURLOPT_POST, 1);
curl_setopt($ch, CURLOPT_POSTFIELDS, 'access_token='.$accessToken['access_token'].'&scope='.$provider['scopes']);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$resource = json_decode(curl_exec($ch), true);
curl_close($ch);

if(array_key_exists('error', $resource)) {
    echo 'Got error: '.htmlspecialchars($accessToken['error_description']).' ('.htmlspecialchars($accessToken['error']).')';
    echo '<a href="login.php">Try again!</a>';
    exit;
}

var_dump($resource);
echo '</pre>';
```