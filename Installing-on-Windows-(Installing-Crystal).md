So you want to install Crystal on Windows! You can follow this guide or [this guide](https://crystal-lang.org/install/).

Assuming you have Windows, you can do this quite easily. First, start by opening the Microsoft Store and searching for `Debian`- this is a Linux distribution you can run on Windows provided you have WSL enabled. If you do not have this option in the Windows Store yet, [follow this guide](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

Once you've downloaded Debian, open it up and run these commands in order. Note that some may ask you for confirmation (it will say `[Y/n]` or `[y/N]`- just type `y` and press enter):

`sudo apt-get update`

`sudo apt-get install curl`

`curl -sL "https://keybase.io/crystal/pgp_keys.asc" | sudo apt-key add -`

`echo "deb https://dist.crystal-lang.org/apt crystal main" | sudo tee /etc/apt/sources.list.d/crystal.list`

`sudo apt-get update`

`sudo apt-get install crystal libxml2-dev libyaml-dev`

At this point, if no errors have occurred, you should have Crystal installed! Now, you can follow the installation guides on my tools to get them working.
