

### Install basic dependencies
```shell
sudo apt update
sudo apt install -y build-essential libssl-dev zlib1g-dev libncurses5-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
``` 

### Python 3.12.1 source code download
```shell
cd /usr/src
sudo wget https://www.python.org/ftp/python/3.12.1/Python-3.12.1.tgz
sudo tar xzf Python-3.12.1.tgz
``` 

### Python compile and install
```shell
cd Python-3.12.1
sudo ./configure --enable-optimizations
sudo make altinstall
``` 

### Default python version modify (option)
```shell
sudo update-alternatives --install /usr/bin/python3 python3 /usr/local/bin/python3.12 1
sudo update-alternatives --config python3
``` 

### Pip update
```shell
sudo update-alternatives --install /usr/bin/pip3 pip3 /usr/local/bin/pip3.12 1
``` 