## Prerequisites
### Hatch
* https://hatch.pypa.io/latest/install/

## Usage (scripts)
From the repo root, any of the scripts can be run with:
```
hatch run python <script path>
```
For example:
```
hatch run python .\scripts\fira\run_fira_twr\run_fira_twr.py -h
```
will show the help for the run_fira_twr.py script

### Basic two way session:

Open two terminals in the uwb_app directory, in one terminal type:

```
hatch run python .\scripts\fira\run_fira_twr\run_fira_twr.py -p COM18 --controlee -t -1
```

In the other:
```
hatch run python .\scripts\fira\run_fira_twr\run_fira_twr.py -p COM11 -t -1
```


`-t -1` is used to set the ranging session duration to forever, by default it would end after 10 seconds


`--controlee` sets one of the devkits up as the controlee/responder, the default is that controlee is false and so without this flag it will automatically set it up as an initiator

## Usage (app)
Placeholder will add later
