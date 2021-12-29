The package certainly contains a lot of functions and therefore they need to be talked about one by one.

# About the functions

All the functions in the [mangadex_library.dart](https://github.com/Riktam-Santra/mangadex_library/blob/main/mangadex_library/lib/mangadex_library.dart) file are http requests that are separated into two functions, one gets the response and the other function (which is the one usually called) parses the response by the first function and returns a class with the parsed Json data.

They are separated like this because you may only need the response function sometimes. For example, when checking for rate limits or when using a custom Json model.

# Tokens

The API upon using the [login endpoint](https://api.mangadex.org/docs.html#operation/post-auth-login) returns a JWT in Json form which has two fields, session and refresh.

The session token is used to get user related data and to retrieve manga pages, **the token remains valid for 15 minutes**.

The refresh token is used to refresh the session token when it's time limit has expired. It uses the [refresh endpoint]() and returns back the refreshed session token but **does not ** return another refresh token. **The refresh token can be used for 30 days** after which a re-login will be required.

The advantage of using a refresh token rather than logging in again and again is because of the rate limit difference. Below is a table for comparison of their rate limits:

| Endpoint | Requests per time period | Time period in minutes|
|-------------|--------------------------|------------------------|
| **POST** /auth/login | 30 | 60 |
| **POST** /auth/refresh| 60 | 60 |

For more info upon rate limits of different endpoints can be found at the [Rate Limit Table](https://api.mangadex.org/docs.html#section/Rate-limits) of the Mangadex API documentation.

