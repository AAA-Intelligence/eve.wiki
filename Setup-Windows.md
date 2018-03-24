After cloning the repository, we first have to install the following dependencies:

- Go 1.10 or newer
- Python 3.6 or newer
- GNU make

This can be done easily by using the [scoop package manager](https://github.com/lukesampson/scoop).
To install scoop, run the following commands:

```powershell
set-executionpolicy remotesigned -s currentuser
iex (new-object net.webclient).downloadstring('https://get.scoop.sh')
```

After scoop has been installed, the dependencies can be installed as follows:

```powershell
scoop install go python make
```

With these in place, we can install the Python dependencies by running the following commands in the root of the repository:

```powershell
pip install -r bot\requirements.txt
```
Last but not least, the pattern model has to be trained by running the following command:

```powershell
python -m bot train-patterns
```

----

Missing:
- Setup GOPATH
- Install Go dependencies
- Repository has to be cloned to `$GOPATH/src/github.com/AAA-Intelligence/eve`