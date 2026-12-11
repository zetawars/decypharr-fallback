# Security

Please don't report security problems in public issues.

Report them privately through GitHub: the repository's **Security** tab → **Report a vulnerability**. You'll get a reply as soon as the maintainer can look at it.

Only the latest release is supported.

decypharr-fallback is meant to run on a private Docker network next to your *arrs. It has no authentication of its own: it passes the *arr's Decypharr credentials through, and it holds your qBittorrent credentials. Don't expose its port to the internet.
