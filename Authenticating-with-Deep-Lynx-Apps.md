## Prerequisite
You must have created an application - see [Create Deep Lynx App](https://github.com/idaholab/Deep-Lynx/wiki/Creating-a-Deep-Lynx-App) and have access to its id and secret keys.

## Application
Using the application flow this is the process for identifying and gaining access tokens for Deep Lynx users. This flow is as close as possible to the OAuth2 Authorization Code grant flow, with all parameter names being pulled directly from the specification.

1. Users are redirected from the registered application to the Deep Lynx identity provider.
2. Users are either authenticated or registered and logged in by Deep Lynx.
3. Users choose to either approve or deny your application's request to act on their behalf.
4. Users are redirected back to your application with a short-lived exchange token.
5. Your application exchanges the short-lived token for a 12-hour access token.

### 1. Users are redirected to request Identity
Users should be redirected to this url `{deeplynxURL}/oauth/authorize` with the parameters listed below as query parameters.

| | | |
| ------------- | ------------- | ----------|
| grant_type | `string` | *required*: must contain the value "authorization_code" (support for further requests coming soon) |