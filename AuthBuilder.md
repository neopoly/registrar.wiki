# AuthBuilder

Registrar transforms the data of the previous passed authentication mechanism into an [own schema](https://github.com/JanOwiesniak/registrar/wiki/Registrar-Schema).

This schema is stored in the Rack environment under the key `registrar.auth`.

It does't matter what kind of authentication mechanisms you are using as long it is [Rack](https://github.com/rack/rack) based and it exists an `AuthBuilder` which transforms the data from the previous authentication process into the schema registrar understands.

[Here](https://github.com/JanOwiesniak/registrar/blob/master/lib/registrar/auth_builder/omni_auth.rb) is an example that transforms the [OmniAuth Auth Hash Schema](https://github.com/intridea/omniauth/wiki/Auth-Hash-Schema) into the [Registrar Schema](https://github.com/JanOwiesniak/registrar/wiki/Registrar-Schema).