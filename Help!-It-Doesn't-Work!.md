Something going wrong when installing or running the packages? It could be a bug, but it may also be due to environmental issues. This page lists some of the reasons things may go haywire, barring bugs in the packages.

## "Core installation failed"
The `php-integrator-base` package downloads a specific version of the core in order to do the heavy lifting. This only happens once after the base package is installed and you will be notified it is happening via a popup. Sometimes, however, this may fail.

Composer is used to install the core (but it is *not* required to be installed, see below). Open your developer tools (`Ctrl-Shift-I` on some platforms or in the menu via `View -> Developer -> Toggle Developer Tools`). Output from Composer is logged here. If Composer is complaining about something, you'll see it here. This includes things such as
  * [Not having the right requirements](https://php-integrator.github.io/#what-do-i-need), such as missing the sqlite or mbstring extension.
  * [Composer may have gone over its rate limit.](https://getcomposer.org/doc/articles/troubleshooting.md#api-rate-limit-and-oauth-tokens)

There seem to be a few misconceptions about this as well. _You don't actually require Composer to install the core, it is downloaded and installed into a temporary folder automatically by the base package_.

## "Updating to latest sha failed"
Check if you have an Atom package called `php-integrator-core` installed. If you do, uninstall it and _do not install it again_. It was used in base releases 2.0.x to prevent users from having to install the core manually.

The php-integrator-core package was a hack to install a GitHub project as an Atom package to alleviate manual user intervention. It is now obsolete as of 2.1.x as the core is downloaded to a subfolder of the base package via Composer.