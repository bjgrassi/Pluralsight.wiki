_Texto:_ ![Security Design Considerations](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a06-securing-OpenID-Connect-OAuth-2/src/assets/wiki/01.PNG)

_Vídeo:_ **Angular App Security Big Picture: Security Design Considerations**
***

Token é a credencial temporária que ganhamos ao entrar em algum lugar, como por exemplo, em um prédio comercial.

**Angular App Security Big Picture: Authentication and Authorization**
***

Identity Provider ou STS: Servidor separado das API's do backend e do servidor Web
- Authentication Server
- Authorization Server
- SSO Server
- STS (Security token service)

**Angular App Security Big Picture: Terminology**
***

OpenID Connect te dá uma ideia de que você terá um identity provider, também chamado de IdP, responsável por autenticar os usuários e garantir um id de acesso (token)

**Authenticating with OpenID Connect: Choosing OpenID Connect**
***

Muitas aplicações usam Implicit Flow como forma de manter a segurança da autenticação com STS, mas atualmente é uma prática depreciada. A atual é a Authorization Code Flow com PKCE

**Authenticating with OpenID Connect: Choosing Your OpenID Connect Protocol Flow**
***

Accounts:
- admin@globomantics.com
- alice@globomantics.com
- bob@globomantics.com
- mary@globomantics.com
Password:
- Test123!!!

**Authenticating with OpenID Connect: Logging into the STS**
***

Auth0 e oidc-client são provedores de identidade (STS)

**Connecting to a Different OpenID Connect Provider: Integrating with Other OIDC Providers**
***

Auth0 e IdentityServer são STS

**Connecting to a Different OpenID Connect Provider: Configuring Client Apps, APIs, and Users in Auth0**
***

![Framework vs Cloud Provider](https://github.com/bjgrassi/Pluralsight/blob/master/Angular/a06-securing-OpenID-Connect-OAuth-2/src/assets/wiki/02.PNG)

IdentityServer é open source e Auth0 é uma UI/cloud-based paga

**Connecting to a Different OpenID Connect Provider: Changing the Client Configuration to Connect with Auth0**
***

Auth0 não dá JWT access token por padrão.

**Connecting to a Different OpenID Connect Provider: Changing the Client Configuration to Connect with Auth0**
***

O melhor pra uma single-page app ou client Java app é utilizar duas abordagens: Sessão de autenticação com STS e usar OpenID Connect e OAuth 2 pra geração de tokens entre aplicações de cliente e recursos do back-end

**Enhancing the Security User Experience: Revisiting Token Management**
