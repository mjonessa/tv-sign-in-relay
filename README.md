# TV sign-in relay

A static page that passes an OAuth approval from a phone to a TV app on the same home network.

Some sign-in services only return to an HTTPS address, which a TV can't easily provide. This page receives the
approval and sends the browser on to the TV. It stores nothing, and only forwards to private network addresses.
The approval code can't be used without the PKCE secret, which stays on the TV.
