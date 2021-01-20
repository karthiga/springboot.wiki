
![](https://user-images.githubusercontent.com/225936/105229251-44bdac80-5b29-11eb-8b65-3621e61e737e.png)

The OAuth2 Resource Server with JWT configuration adds the following components mainly:
* **BearerTokenAuthenticationFilter** — Filter responsible for authenticating the incoming requests with JWTs in header.
* **JwtAuthenticationProvider**— The _BearerTokenAuthenticationFilter_ delegates the actual authentication of JWTs to _JwtAuthenticationProvider_ class via the _AuthenticationManager_.
* **JwtDecoder**— The component used by the _JwtAuthenticationProvider_, decodes and validates received JWTs. This validation includes signature validation and JWT expiry validations. The auto-configured _JwtDecoder_ can take the RSA public key (JWT validation key) as a string, from “_jwk-set-uri_” or indirectly via “_jwt issuer uri_”.

In case you need to use custom key store of yours, create custom _JwtDecoder_