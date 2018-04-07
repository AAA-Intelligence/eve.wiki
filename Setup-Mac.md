After cloning the repository, we first have to install the following dependencies:

- Go 1.10 or newer
- Python 3.6 or newer
- GNU make

This can be done easily by using the terminal.

```terminal
sqlite3 eve.sqlite < db/db-script.sql
sqlite3 eve.sqlite < db/createNames.sql
```


With these in place, we can install the Python dependencies by running the following commands in the root of the repository:


```terminal
pip3 install -r bot\requirements.txt
```
Last but not least, the pattern model has to be trained by running the following command:

```terminal
python3 -m bot train-patterns
python3 -m bot train-sentiments
```