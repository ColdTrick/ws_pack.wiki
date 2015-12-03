All API calls related to authentication are listed below.

- [[Get API keys|Get api keys]]
- [[Get a user token|Get token]]

## How to use application API keys

### key based

If you have a valid [[application API token|Get api keys]] you can pass it as the parameter `api_key` in any request that requires API authentication.

Also have a look at [the Elgg documentation](http://learn.elgg.org/en/latest/guides/web-services.html#key-based-authentication).

### HMAC

This is best explained on [the Elgg documentation](http://learn.elgg.org/en/latest/guides/web-services/hmac.html) website.

## How to use the user token

If you have a valid [[user token|Get token]] you can use it by passing it as the parameter `auth_token` in any request that requires user authentication.

Please note that user tokens are only valid for a certain period (default 60 minutes) after which you'll have request a new user token.

Also have a look at [the Elgg documentation](http://learn.elgg.org/en/latest/guides/web-services.html#user-authentication).
