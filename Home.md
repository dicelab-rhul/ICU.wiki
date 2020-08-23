## Local Install & Run

* `git clone git@github.com:dicelab-rhul/ICU.git`
* `cd ICU`
* `python -m icu`


### Options
To see all available command line options: `python -m icu -help`

#### Specifying a Configuration file
ICU uses a configuration file to allow users to modified many aspects of the system, for details see [Configuration](https://github.com/dicelab-rhul/ICU/wiki/Configuration). The configuration file can be specified with the `-c` option.
```
python -m icu -c config.json
```