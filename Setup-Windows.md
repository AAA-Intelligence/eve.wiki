All commands in this section are meant to be executed with Windows PowerShell.

We first have to install the following dependencies:

- Go 1.10 or newer
- Python 3.6 or newer
- GNU make
- Git

This can be done easily by using the [scoop package manager](https://github.com/lukesampson/scoop).
To install scoop, run the following commands:

```powershell
set-executionpolicy remotesigned -s currentuser
iex (new-object net.webclient).downloadstring('https://get.scoop.sh')
```

After scoop has been installed, the dependencies can be installed as follows:

```powershell
scoop install go python make git
```

Now, we have to [setup a a GOPATH as described in the Go wiki](https://github.com/golang/go/wiki/SettingGOPATH).
Then, we can clone the repository into the GOPATH and `cd` into the repository:

```powershell
go get "github.com/AAA-Intelligence/eve"
cd $env:GOPATH\src\github.com\AAA-Intelligence\eve
```

With these in place, we can install the Go and Python dependencies by running the following commands in the root of the repository:

```powershell
make deps
pip install -r bot\requirements.txt
```

Now, the trained `models` and underlying `chat-data` folders have to be moved into the the directory `eve\bot\`. If these have not been supplied to you, see [Training the models](Training-the-models) for further information.
With these in place, the bot server can be started:

```powershell
make
```

The bot server is now running at `http://localhost:8080`.