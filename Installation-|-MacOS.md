### [Home](https://github.com/p0ntsNL/hodlv2/wiki) · [Installation](https://github.com/p0ntsNL/hodlv2/wiki/Installation) · [Configuration](https://github.com/p0ntsNL/hodlv2/wiki/Configuration) · [Releases](https://github.com/p0ntsNL/hodlv2/wiki/Releases)

## MacOS

The following guide can be used for installation on MacOS

### Steps

1. Install MongoDB
3. Install Brew
3. Install Python3.9
4. Install dependencies
5. Clone the repository
6. Install, create and activate a virtual environment
7. Install pip requirements
8. Deactivate virtual environment
9. Run the bot

### Install MongoDB

We use MongoDB as the backend database for all trade and market data, make sure to install MongoDB on your system before continuing.

- [MacOS](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-os-x/)

Make sure MongoDB is running upon continuing.

### Install Brew

```/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"```

Click [here](https://brew.sh/) for more information.

### Install Python3.8 or higher

```
# Install python through brew
brew install python3

# Verify python version >= 3.8
python3 --version
```

### Install dependencies

After installing the requirements, you need to install a few additional packages:

```
# install pip
curl https://bootstrap.pypa.io/get-pip.py | python3

# install git
brew install git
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

```(env) p0nts@mac:~/home/p0nts/hodlv2/#```

### Install the required pip3 dependencies into the virtual environment

Now you can install the desired pip3 dependencies inside your isolated virtual environment:

```
# install pip3 requirements
pip3 install -r requirements.txt
```

### Deactivate the virtual environment

You are now finished, the virtual environment is equipped with everything it needs to run the bot. You can deactivate the virtual environment by running `deactivate`.

Your terminal should now be back to normal.

`p0nts@mac:~/home/p0nts/hodlv2/#`

### Now you can run the bot

#### Start the bot manually or in a screen session

```
# add project directory to PYTHONPATH
export PYTHONPATH=$PYTHONPATH:<path_to_hodlv2>

# start bot
env/bin/python3 hodlv2/main.py

# Start the web-interface
env/bin/python3 hodlv2/web/run.py
```

If everything is ok:

- You should see the following message in your console: `Starting HODLv2 <version>`
- You should be able to visit the web-interface through: http://localhost:8080 (or different if you've updated config.py)