This page introduces the way to setup our development environment. (Exclude Android)

### Install Git

Download and install Git from [this website](https://git-scm.com/). If you are using a mac, you can install git in a easier manner:
* Open your terminal, and enter `git`.
* If `git` has been installed on your mac, you will see the git command usage message. Then we are done here.
* If `git` has not been installed on your mac, you will see dialog with `install` button, click `install` to install git on your mac.

### Install pip

See [this website](https://pip.pypa.io/en/stable/installing/) for details about pip installation.

### Install virtualenv

See [this website](https://virtualenv.pypa.io/en/latest/installation.html) for details about virtualenv installation.

### Setup PyCharm

> Use [JetBrains Student Pack](https://www.jetbrains.com/student/) to use professional developer tools from JetBrains for free.

#### Download [PyCharm Professional](https://d1opms6zj7jotq.cloudfront.net/python/pycharm-professional-2016.1.exe)
#### Install PyCharm

**Important theme configurations:** For your eye-protection, use Darcula theme please. See the picture below:

![63q 1 9 7klun a7 np0cm](https://cloud.githubusercontent.com/assets/6743894/14068748/4605d17e-f45b-11e5-84bc-d37e968a05b3.png)

* After installation, we can now import our project from Github. On Welcome window of PyCharm, click `Check out from Version Control`, then click `Github` from the dropdown. 

![1uzi_r_cf vc mv 48y2 xj](https://cloud.githubusercontent.com/assets/6743894/14068769/b4dcfb68-f45b-11e5-870d-f8782a65a854.png)

* If the following error dialog popped up, don't panic. Click `OK` first,

![f t l3px 5 c3 w](https://cloud.githubusercontent.com/assets/6743894/14068783/fafb291c-f45b-11e5-9a7f-224daf356436.png)

then click `Configure` button on the right bottom of the Welcome window and choose `settings`(or `preferences` if you are using mac) from the dropdown. On the `Default Settings` window, find `Version Control` section, expand it and click `Git` item. You can see the following configuration panel:

![kbo ig k 50ky pb uto](https://cloud.githubusercontent.com/assets/6743894/14068847/97c43396-f45d-11e5-9f56-038d9c17cd41.png)

Now we need to change the `Path to Git executable`. If you are using Windows, you can find your git executable in your git installation directory's `bin` folder. If you are using mac, your git executable path might be `/usr/bin/git`. For all unix system(including mac os), open terminal and enter `which git` to get your git executable path. Paste your Git executable path in the configuration panel and click `OK` to save the changes.

Redo Step 1 to continue.

* Fill up the following dialog. Our Git Repository URL is `https://github.com/LeightonStreet/LingoBarter`. The parent directory of our project can be any existed folders on your computer.

![ecd6 h yfpw 4mu_0947 8j](https://cloud.githubusercontent.com/assets/6743894/14068919/27e2f146-f45f-11e5-8631-2a7ab60d8dc9.png)

Then click `Clone`.

* Now we need to configure our local python environment. In File menu (or PyCharm menu if you are using mac), click Settings menu item (or Preferences menu item if you are using mac). Find `Project: LingoBarter` section, expand it and click `Project Interpreter` item. 

![ef d cnu bma2lt pg6ngp](https://cloud.githubusercontent.com/assets/6743894/14068951/ed11f0e8-f45f-11e5-9162-9daab20db53e.png)

Click the gear icon at right top of the configuration panel. In the dropdown, choose `Create VirtualEnv`. In the newly popped up dialog, fill the `Name` field with value `env`, fill the `Location` field by choosing the root directory of our current project (PyCharm will automatically add `env` at the end of your chosen directory, if not, add it yourself). See the following filled up dialog:

![1 j rs mz_o6rrws y 6a4](https://cloud.githubusercontent.com/assets/6743894/14068993/d5473080-f460-11e5-8a0b-e46ad3a0d39e.png)

Click `OK` to finish creating the virtual environment. Then Click `OK` to save the configuration changes. After that, you will see a folder named `env` in your project explorer. 

![6gqifn37fd cuap p bqb4](https://cloud.githubusercontent.com/assets/6743894/14069013/53051654-f461-11e5-9d91-bbb05681375b.png)

After creating the virtual environment, we need to install all the required dependencies. Open your terminal, `cd` to the root directory of our project, and enter the following commands:
```bash
# This means a comment!

# enter virtual environment
$ source env/bin/activate

# install all dependencies
$ pip install -r requirements/requirements.txt
$ pip install -r requirements/development.txt
$ pip install -r requirements/testing.txt

# to exit the virtual environment
$ deactivate
```

### Setup MongoDB

See [`README.md`](https://github.com/LeightonStreet/LingoBarter/blob/master/README.md#mongo)

### Start Project

See [`README.md`](https://github.com/LeightonStreet/LingoBarter/blob/master/README.md#create-admin-user-sample-data-and-run)
