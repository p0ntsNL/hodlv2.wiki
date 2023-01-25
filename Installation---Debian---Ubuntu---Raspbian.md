## Ubuntu / Debian / Raspbian

The following guide can be used for installation on Ubuntu, Debian or Raspbian.

### Requirements

Before installing HODLv2, you need to install some additional requirements:

- [Python >= 3.8.x](https://docs.python-guide.org/starting/installation/)
- [MongoDB](https://www.mongodb.com/docs/manual/administration/install-community/)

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

### Deactivate the virtual environment and run the bot

You are now finished, the virtual environment is equipped with everything it needs to run the bot. You can deactivate the virtual environment by running `deactivate`.

Your terminal should now be back to normal.

`p0nts@odroid:~/home/p0nts/hodlv2/#`

Last but not least, you can now run the bot from the root of the projects directory.

```
env/bin/python3 hodlv2/main.py
```

If everything is ok, you should see the following message in your console: `Starting HODLv2 <version>`