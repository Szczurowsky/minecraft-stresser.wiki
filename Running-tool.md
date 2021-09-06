# Running the tool

## Setup
Everything to run this tool is just installed python which can be downloaded [from python official website](https://www.python.org/downloads/)

## Usage
Basicly you just python script with few options:
* **-t** - Duration of test
* **-th** - Threads spawned by multiprocessing pool (more - faster but higher CPU usage)
* **-a** - Address of tested server
* **-p** - Port of tested server
* **-pps** - Number of packets that will be sent per second
* **-m** - Name of used module
* **-pv** - **OPTIONAL** Protocol version. Some module requires correct protocol version for example login_spam