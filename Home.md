## Welcome to the MineCloud wiki! 
Here, we will go over the basics such as installation of MineCloud, to more advanced usages such as creating your own Minestack Server Implementations. Before continuing on exploring the wiki, please refer to the [README](https://github.com/MazenMC/MineCloud/blob/master/README.md) to understand what is _MineCloud_ and if it fits your needs.

### Different Modules and their Functionalities

* Core

  The Core is what it sounds like, this is the base of all MineCloud modules and provides MongoDB Model implementations, allowing ease of access to objects in the database. The Core also includes a small Redis wrapper to provide easy reading and writing of messages across the network.

* Controller

  The Controller is the whole brains of the system, the controller sends requests to create servers/bungees on daemons for nodes assigned to the network. The Controller additionally makes the decisions of "what to do" during crashes or casual shut downs; by default, this is to create a new server/bungee accordingly to the assigned scale. The Controller also provides a method for plugins to interfere with these processes and take their own actions for customization.  

* Daemon

  The Daemon essentially performs requests sent from the controller, and reports data on the system for node-finding algorithms performed on the controller. These requests can be sent from a server-side plugin or a bungee-side plugin however, by default requests are only made by the controller. The Daemon accesses the remote Docker API through the default Unix socket; this is done instead of sending API requests directly from the controller to remove the need of a private network for security, as well as allow requests from the server and bungee side without forcing them to use the Docker API themselves.

* Bungee

  The Bungee module is a proxy-side Bungee plugin used to connect all the servers together using BungeeCord, it also balances players across the network finding the most efficient server to connect to based on already online players (the algorithm for finding the most efficient server is to be improved in the future).

* Bukkit

  The Bukkit module is a server-side Bukkit plugin used to report data about the server, as well as track basic player data for remote access. 