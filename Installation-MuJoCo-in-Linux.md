# MuJoCo-py Installation guide for Linux User

### Test environment 
```
OS: Ubuntu 16.04 - virtualbox 
python version: 3.5.2
MuJoCo version: 150 
```

### gym installation
```
git clone https://github.com/openai/gym.git
cd gym
python3 setup.py install
```
### MuJoCo file Download 

MuJoCo-pro 150 version [download](https://www.roboti.us/download/mjpro150_linux.zip)

then, Unzip `mjpro150_linux.zip` file to `~/.mujoco/mjpro150/` 

successful structure is below:

![](https://i.imgur.com/1KTwXNU.png)

`$HOME/.mujoco/mjpro150/`, it will be OK.

### Get 30-day Trial license
Obtain a computer id using the `getid` program [download](https://www.roboti.us/getid/getid_linux)

Execution screen of `getid`:

<img src="https://i.imgur.com/dy3V2fU.png" width=500>

Obtain the [Mujoco license](https://www.roboti.us/license.html) with the computer id

<img src="https://i.imgur.com/ukS2CTR.png" width=500> 

<br>
After successful submission, you get an e-mail from 'Roboti LLC Licensing' containing the license file 'mjkey.txt'
<br>

<br>
Submit result 
<br>
<img src="https://i.imgur.com/9st2L1n.png" width=500>

<br>
e-mail from 'Roboti LLC Licensing'
<br>
<img src="https://i.imgur.com/toOlmFN.png" width=500> 

In e-mail, `mjkey.txt` file is your trial license file. Be careful.

move `mjkey.txt` to `~/.mujoco/`

like this:

<img src="https://i.imgur.com/C3CBZQt.png" width=300> 

But if you test whether succeed MuJoCo installation, 

Copy `mjkey.txt` to ~/.mujoco/mjpro150/bin/ 

`$ cp mjkey.txt ~/.mujoco/mjpro150/bin/`


### `mujoco_py` installation 
```bash
$ git clone https://github.com/openai/mujoco-py.git
$ cd mujoco-py
$ pip3 install -r requirements.txt
$ sudo python3 setup.py install
```

### Setup Environment Variable

Write below command in `~/.bashrc` file
```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/.mujoco/mjpro150/bin
```

### Install (so many) packages 
```bash
sudo apt-get install build-essential autoconf libtool pkg-config python-opengl python-pil \
python-pyrex python-pyside.qtopengl idle-python2.7 qt4-dev-tools qt4-designer libqtgui4 \
libqtcore4 libqt4-xml libqt4-test libqt4-script libqt4-network libqt4-dbus python-qt4 python-qt4-gl \
libgle3 python-dev libgl1-mesa-dev libgl1-mesa-glx libosmesa6-dev python3-pip python3-numpy python3-scipy \
libglew-dev patchelf
```

### Install GCC-7
```bash
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt install g++-7 -y
```

### Setup `alias` in `~/.bashrc`
```bash
alias gcc=‘gcc-7’
alias cc=‘gcc-7'
alias g++=‘g++-7’
```


### Test Activation Key
Execute below command:
```bash
cd $HOME/.mujoco/mjpro150/bin 
./simulate
```

### Test `mujoco-py`
```python
$ python3
>> import mujoco_py
>> import gym
>> env = gym.make('Hopper-v2')  # or 'Humanoid-v2' 
>> env.render()
```

For me, it sometimes raises `CompileError` about `gcc` or `cython`. 
Then, i try to re-install `mujoco-py`.



### TMI (Too Much Information)

### If you are windows user and want to make shared folder in virtualbox

It's helpful references for me to make shared folder in virtualbox.
- https://askubuntu.com/questions/161759/how-to-access-a-shared-folder-in-virtualbox
- https://extrememanual.net/10063

### For shared folder permission 

`$ sudo gpasswd -a [사용자명] vboxsf`
