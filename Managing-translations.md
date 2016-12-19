## Managing translations

All the translation work is managed on [Transifex](https://www.transifex.com). To sync translation files on Transifex and those versioned with the source code itself, we use [The Transifex Client](http://docs.transifex.com/client/). To get it up and running you can follow the [Client installation guide](http://docs.transifex.com/client/setup/). For more informations about, see the [Client Usage](http://docs.transifex.com/client/#client-usage).

With the Client installed, the most common operations are really simple. From the `web-ui` directory:

* `tx pull -a --minimum-perc=100` to pull the most recent version of 100% translated languages from Transifex
* `tx push -s` to push the source (-s) language to Transifex. Do not push translation files, always translate on Transifex

After pulling the updates from Transifex, you might see differences pointed by git. You should review and commit these changes.

*Important:* since the Transifex Client uses api calls to communicate with Transifex, you need a Transifex account to use it.
You also need to configure the `~/.transifexrc`file. See the template [Client Configuration] (https://docs.transifex.com/client/client-configuration).
