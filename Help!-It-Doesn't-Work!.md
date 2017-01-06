Something going wrong when installing or running the packages? It could be a bug, but it may also be due to environmental issues. This page lists some of the reasons things may go haywire, barring bugs in the packages.

## Core Installatation Failed
The `php-integrator-base` package downloads a specific version of the core in order to do the heavy lifting. This only happens once after the base package is installed and you will be notified it is happening via a popup. Sometimes, however, this may fail. Here are a few things you can check:

* Open your developer tools (`Ctrl-Shift-I` on some platforms or in the menu via `View -> Developer -> Toggle Developer Tools`). Output from Composer is logged here. If Composer is complaining about something, you'll see it here. This includes things such as
  * [Not having the right requirements](https://php-integrator.github.io/#what-do-i-need), such as missing the sqlite or mbstring extension.
  * [Composer may have gone over its rate limit.](https://getcomposer.org/doc/articles/troubleshooting.md#api-rate-limit-and-oauth-tokens)