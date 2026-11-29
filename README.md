# fhp-callback

A static return page for family-health-pull (an Epic SMART on FHIR patient app). It forwards the one-time sign-in reply to the local listener at http://127.0.0.1:8765/callback. It stores nothing and loads nothing else. The code is useless without the PKCE verifier and the private key, both of which stay on the local machine.
