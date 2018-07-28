## 0. Test environment 
```
OS: Ubuntu 16.04 / x86_64
python version: 3.5.2
pytorch : 0.4.0
cuda : 9.0
cudnn : 7.0.5 for cuda 9.0
```

## 1. Installation manual for Linux

### Download and install cuda & cudnn
#### Link to the official homepage for cuda 9.0
https://developer.nvidia.com/cuda-90-download-archive?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1604&target_type=deblocal

#### Link to the official homepage for cudnn 7.0.5
You need Nvidia account for downloading cudnn

https://developer.nvidia.com/rdp/cudnn-archive


### Make and activate virtual environment
```
$ virtualenv pg_travel -p python3
$ source pg_travel/bin/activate
```
replace pg_travel with your favor name.

### Clone Unity ml-agent repository and install it with the prerequisites
```
$ git clone https://github.com/Unity-Technologies/ml-agents
$ cd ml-agents/python
$ pip install .
```

### Clone pg_travel repository and install the prerequisite
```
$ git clone https://github.com/reinforcement-learning-kr/pg_travel
$ pip install tensorboardX
```
Note that the prerequisites other than tensorboardX are installed when installing Unity ml-agents

### Install pytorch
```
pip3 install http://download.pytorch.org/whl/cu90/torch-0.4.0-cp36-cp36m-linux_x86_64.whl
pip3 install torchvision
```
Refer download manuals for other platforms from [the official homepage](https://pytorch.org/)

## 2. User Manual