Xyna provides multiple ways to authenticate a user. One way is to login with a Xyna User and a corresponding password. Another way is to use an LDAP server.

Zeta implements both of these options but is ready to learn more authentication options. The `AuthLoginComponent` offers either way dependent on the setting inside `environment.ts` and `environment.prod.ts`, respectively.

## Login as a Xyna user
Set `environment.zeta.auth.credentialsLogin` to `true`.

## Login towards an LDAP
Set `environment.zeta.auth.smartCardLogin` to `true`.
