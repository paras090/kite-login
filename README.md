# kite-login

Static relay page for a personal Kite Connect app's login redirect. After a
Kite login it forwards the one-time `request_token` to a private push topic
passed in via `redirect_params`, where the owner's own machine completes the
login. No data is stored; a request token is useless without the app's API
secret.
