Fixed
~~~~~

- ``OpenIDCode``, ``OpenIDImplicitGrant`` and ``OpenIDHybridGrant`` reject an
  OpenID Connect request without ``redirect_uri`` with an ``invalid_request``
  error, as OpenID Connect Core §3.1.2.1, §3.2.2.1 and §3.3.2.1 require. The
  server does not redirect this error, and no longer redirects the user to the
  default redirect URI of the client. A request without the ``openid`` scope
  still uses the default redirect URI. :issue:`712`
