Within Viper repository, there is a file called serverConfig.json.

This file configures Viper's server listening ports for OSC messages.

Example of serverConfig.json:

    {
        "NumberOfPorts": 3,
        "StartPort": 11000
    }

`NumberOfPorts` will determine how many ports Viper's server will open.
`StartPort` will determine the port number Viper will start opening from.

From above example, Viper will open ports 11000, 11001, 11002.