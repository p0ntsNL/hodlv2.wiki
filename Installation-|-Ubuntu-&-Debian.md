### [Home](https://github.com/p0ntsNL/hodlv2/wiki) · [Installation](https://github.com/p0ntsNL/hodlv2/wiki/Installation) · [Configuration](https://github.com/p0ntsNL/hodlv2/wiki/Configuration) · [Releases](https://github.com/p0ntsNL/hodlv2/wiki/Releases)

## Ubuntu / Debian

The following guide can be used for installation on Ubuntu or Debian.

### Steps

1. Install MongoDB
2. Make sure Python 3.8 or higher is installed
3. Install dependencies
4. Clone the repository
5. Install, create and activate a virtual environment
6. Install pip requirements
7. Deactivate virtual environment
8. Run the bot

### Install MongoDB

We use MongoDB as the backend database for all trade and market data, make sure to install MongoDB on your system before continuing.

- [Ubuntu](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/)
- [Debian](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-debian/)

Make sure MongoDB is running upon continuing.

### OS version recommendations

Unless you know what you are doing... make sure to install at least the following OS versions, which have python3.8 or higher already pre-installed to the system.

- Debian Bullseye or higher
- Ubuntu 20.04 or higher
- Raspbian Buster or higher

### Install dependencies

After installing the requirements, you need to install a few additional packages:

```
# update repository
sudo apt-get update

# install packages
sudo apt-get install -y python3-pip python3-venv python3-dev git curl
```

### Clone the repository

> :warning: **Version considerations**
> 
> When cloning the repository, the default working branch is 'main', this branch contains the latest stable release of HODLv2.
You may also choose to use the 'develop' branch, which contains all new features but could include bugs that can break the system.
Use the 'develop' branch with caution.

You can now clone HODLv2 into your desired project directory from the [hodlv2 GitHub repository](https://github.com/p0ntsnl/hodlv2):

```
# Choose between stable or unstable (new features).

# for stable (main)
git clone https://github.com/p0ntsnl/hodlv2.git
cd hodlv2
git checkout main # should be already checked in

# for unstable (develop)
git clone https://github.com/p0ntsnl/hodlv2.git
cd hodlv2
git checkout develop
```

### Install, create and activate a virtual environment

From the project directory, run the following commands to install, create and activate a virtual environment.

```
#install virtualenv
pip3 install virtualenv

# create virtual env
python3 -m venv env

# activate virtual env
source env/bin/activate
```

You should notice that your terminal path includes env, signifying an activated virtual environment.

```(env) p0nts@odroid:~/home/p0nts/hodlv2/#```

### Install the required pip3 dependencies into the virtual environment

Now you can install the desired pip3 dependencies inside your isolated virtual environment:

```
# install pip3 requirements
pip3 install -r requirements.txt
```

### Deactivate the virtual environment

You are now finished, the virtual environment is equipped with everything it needs to run the bot. You can deactivate the virtual environment by running `deactivate`.

Your terminal should now be back to normal.

`p0nts@odroid:~/home/p0nts/hodlv2/#`

### Now you can run the bot

#### Start the bot manually or in a screen session

```
# add project directory to PYTHONPATH
export PYTHONPATH=$PYTHONPATH:<path_to_hodlv2>

# start bot
env/bin/python3 hodlv2/main.py

# Start the web-interface (default: 0.0.0.0:8080)
env/bin/python3 hodlv2/web/run.py
```

If everything is ok:

- You should see the following message in your console: `Starting HODLv2 <version>`
- You should be able to visit the web-interface through: http://localhost:8080 (or different if you've updated config.py)

#### Start the bot with systemd

In the root of the repository, you can find `hodlv2-bot.service` and `hodlv2-web.service`. Move these over to systemd, update the paths, reload the daemon and start the bot through systemd.

```
# move service files to the correct directory
cp hodlv2-bot.service /etc/systemd/system/hodlv2-bot.service
cp hodlv2-web.service /etc/systemd/system/hodlv2-web.service

# edit WorkingDirectory / Environment / ExecStart in both files
vi /etc/systemd/system/hodlv2-bot.service
vi /etc/systemd/system/hodlv2-web.service

# reload systemd daemon
systemctl daemon-reload

# Start the bot
systemctl start hodlv2-bot

# Start the web-interface
systemctl start hodlv2-web
```

If everything is ok:

- You should see the following message in your console: `Starting HODLv2 <version>`
- You should be able to visit the web-interface through: http://localhost:8080 (or different if you've updated config.py)