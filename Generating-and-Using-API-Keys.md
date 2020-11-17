A user may generate as many API Key/Secret pairs as they choose. These Key/Secret pairs will be used to gain an access token to Deep Lynx in order to access the API on behalf of the user. Generally Key/Secret pairs are used by third-party integrations that do not require, or cannot have, user interaction. API Key/Secret pairs make it possible for an application to independently fetch an access token for interacting with Deep Lynx on behalf of the user.

## Generating API Key/Secret pairs
1. Login to Deep Lynx (go to `{yourDeepLynxUrl}/` in your browser) and navigate to the Profile page (should be the page you see on login)
2. Push the "Create New Key/Pair" button (show image here)
3. User is then redirected back to the profile page - if key/secret pair creation is successful a banner will appear on top with the new key and secret pair. WRITE THEM DOWN as this will be the only time you will see a key/secret pair's secret.

## Using an API Key/Secret pair
Now that you have a valid key/secret pair you can now request an access token (see TODO ADD LINK TO ACCESS TOKEN).

1. Create and send a POST request to `/oauth/token`. The POST request must have the following headers set

| | |
| ------------- | ------------- |
| `x-api-key` | The API key from your key/secret pair |
| `x-api-secret` | The API secret from your key/secret pair |
| `x-api-expiry` | A string describing time span [vercel/ms](https://github.com/vercel/ms) - e.g `2 days`, `10h`, `7d`

2. Use the response value as an [Bearer Token](https://swagger.io/docs/specification/authentication/bearer-authentication/) when making any further API calls against Deep Lynx