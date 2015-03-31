# Registrar Schema

* `provider`
  * `name` - The provider with which the user authenticated (e.g. 'facebook')
  * `uid` - An identifier unique to the given provider (e.g. '100000100277322')
  * `access_token` - Supplied by the provider (e.g. 'CAACEdEose0cBABZBEayxJNmeCRdvrwT6RbiEbtYUyAZCY24E5xxCoPQJ0oCVR8XFsUEtTpnMjwrRMwvjliQe2xDRM2c76ONriaNQaMwuAKH1YjQki9lK8evIkN18TqPopB1blbeRuOIkes2l4JQ3Ga7HL9vHXHqhAjcbuZCHKhtOJMulZAN1wfWMlOxF7bBZCW0TdzJz654CW7ErAsIPj')
* `profile`
  * `name` - The name of the authenticated user
  * `email` - The email of the authenticated user
  * `location` - The location of the authenticated user
  * `image` - A image / avatar of the authenticated user
* `trace`
  * `ip` - The current ip of the authenticated user
  * `user_agent` - The current user agent of the authenticated user
  * `timestamp` - The timestamp when the user authenticated through the provider