To install brs-islands, run the following commands:

`git clone https://github.com/brickadia-community/brs-islands.git`

`cd brs-islands`

`shards install`

`shards build`

At this point, brs-islands should be compiled. You can edit the settings for brs-islands by opening your file explorer and going to the path `\\wsl$`. From there, navigate to the folder `home`, then whatever folder is inside, then `brs-islands`, and rename `template_config.yml` to `config.yml`, and open it. You can change the island generator settings here. Be sure to save when you're done.

When you're ready to create the island, you can produce a `.brs` by running `./bin/brs-islands`. This will create (by default) `island.brs` in the folder you were just in on your file explorer. You can move it to your Brickadia save directory by opening the Builds shortcut in your Brickadia game directory, and dragging in the `island.brs` file. Now you can load it in-game!

## Setting up the generator to save in your Builds directory

You can configure `config.yml` to save to your Builds directory. Copy the path to your Builds directory and change the `C:\` to `\mnt\c\`. If your Builds directory is not on your C drive, change the letter to whatever else it is, e.g. `X:\` to `\mnt\x\`. Finally, add `\island.brs` to the end. With this changed path, change `output_path: island.brs` to `output_path: <your new path>`. Your new path might look something like `\mnt\c\users\your-username\appdata\local\brickadia\saved\builds\island.brs`.