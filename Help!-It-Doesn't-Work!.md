Something going wrong when installing or running the packages? It could be a bug, but it may also be due to environmental issues. This page lists some of the reasons things may go haywire, barring bugs in the packages.

## "Core installation failed"
The `php-integrator-base` package downloads a specific version of the core in order to do the heavy lifting. This only happens once after the base package is installed and you will be notified it is happening via a popup. Sometimes, however, this may fail.

Composer is used to install the core (but it is *not* required to be installed, see below). Open your developer tools (`Ctrl-Shift-I` on some platforms or in the menu via `View -> Developer -> Toggle Developer Tools`). Output from Composer is logged here. If Composer is complaining about something, you'll see it here. This includes things such as
  * [Not having the right requirements](https://php-integrator.github.io/#what-do-i-need), such as missing the sqlite or mbstring extension.
  * [Composer may have gone over its rate limit.](https://getcomposer.org/doc/articles/troubleshooting.md#api-rate-limit-and-oauth-tokens)

There seem to be a few misconceptions about this as well. _You don't actually require Composer to install the core, it is downloaded and installed into a temporary folder automatically by the base package_.

## "The socket connection to the PHP server was unexpectedly closed."
The base package communicates with the core via sockets. There are various things that can interrupt this communication:

1. The core (server) dies due to an error. If this happens, you should see output in the developer tools about what went wrong. _If there is no output, you are likely a victim of item 3 instead_ (Report a bug to the core only there is actual error output.)
2. The core (server) process is killed. This can only happen if something on your system (perhaps you, yourself) killed it. (Don't report a bug in this case.)
3. An application or the operating system decides to close the socket connection. In theory, socket connections shouldn't time out, but there have been reports of "soft" (i.e. without an error code) closes of the socket at random intervals. See also [this issue](https://github.com/php-integrator/atom-base/issues/259) and the next paragraph, which should automatically jump into action to fix this.

If the core or server dies, the base package will attempt to restart it. If the socket connection is no longer open, the base package will also attempt to establish a new socket connection to the server in an attempt to recover.

## "Socket connection could not be established."
This happens when the socket could not even be set up. This is likely to happen constantly and immediately after start-up.

Check if there is anything out of the ordinary displayed in the developer tools console of Atom. If you're getting things such as an `ECONNRESET` or an `ETIMEDOUT`, it may be related to firewall or VPN setup, see also [this post](https://github.com/php-integrator/atom-base/issues/259#issuecomment-274293332).

## "Updating to latest sha failed" / "Path must be a string"
Check if you have an Atom package called `php-integrator-core` installed. If you do, uninstall it and _do not install it again_. It was used in base releases 2.0.x to prevent users from having to install the core manually.

The php-integrator-core package was a hack to install a GitHub project as an Atom package to alleviate manual user intervention. It is now obsolete as of 2.1.x as the core is downloaded to a subfolder of the base package via Composer.