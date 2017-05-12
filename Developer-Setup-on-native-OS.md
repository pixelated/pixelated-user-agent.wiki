Please ensure that you have an email user from your preferred LEAP provider. If you don't have access to an existing LEAP provider, you can create an account at [Bitmask mail demo provider](https://mail.bitmask.net/).
Details for developer installations on OSX and Debian distributions are explained below.

### On OSX
First, you will need to install the following dependencies:
* [Command Line Tools for MacOS](http://osxdaily.com/2014/02/12/install-command-line-tools-mac-os-x/)
* Python 2
* [Pip](https://pip.pypa.io/en/stable/)
* [Virtualenv](https://virtualenv.pypa.io/en/stable/)
* [GPG tools](https://gpgtools.org/)

1. Install dependencies (we recommend [Homebrew](https://brew.sh/))

    ```
    $ brew install rbenv openssl npm
    ```

2. Clone the repository

    ```
    $ git clone https://github.com/pixelated/pixelated-user-agent.git
    $ cd pixelated-user-agent
    ```

3. This step will create a virtual environment and install the Pixelated User Agent. If you ever need to activate the virtual environment manually, you can use `source ~/.venvs/pixua/bin/activate`

    ```
    $ make install
    ```

4. This step will run the Pixelated User Agent against the Bitmask mail demo provider (or you can use your favorite LEAP provider)

    ```
    $ make run provider=mail.bitmask.net
    ```

### On Debian distributions

This is the setup for developers. Please run the following commands:

```bash
$ curl https://raw.githubusercontent.com/pixelated/pixelated-user-agent/master/debian_setup.sh | bash
$ cd pixelated-user-agent && source ~/.virtualenv/user-agent-venv/bin/activate
```
