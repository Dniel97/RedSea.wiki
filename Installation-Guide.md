Downloading RedSea
------------------
### Recommended:

#### Windows:
Go to [https://git-scm.com/download/win](https://git-scm.com/download/win) and follow the instructions to install Git in the CMD.

#### Linux:
```
sudo apt install git-all
```

#### Termux:
```
pkg install git
```

#### MacOS
Already installed in Mavericks 10.9 and above

#### After installing Git:
Open the CMD/Terminal:
```
cd [any folder you want RedSea downloaded]
git clone https://github.com/Dniel97/RedSea.git
cd RedSea
mv config/settings.example.py config/settings.py
```


### Alternative:
Click on the green button and click on `Download zip` or you can always use this link: [Download Master ZIP](https://github.com/Dniel97/RedSea/archive/master.zip). Unzip the downloaded `RedSea-master.zip` to any folder you like for example `~/Music`.

After downloading RedSea, rename the file `config/settings.example.py` to `config/settings.py`, now you can set all your preferences inside `settings.py`.


Install RedSea
--------------

#### Linux:
```
sudo apt update
sudo apt install python3 ffmpeg
cd [the folder you downloaded RedSea in]
cd RedSea
pip install -r requirements.txt
```

#### Termux:
```
apt update
pkg update
pkg install python ffmpeg
cd [the folder you downloaded RedSea in]
cd RedSea
pip install -r requirements.txt
```

#### MacOS:
If you haven't already installed Homebew: Run `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`
```
brew install python 
brew install ffmpeg
cd [the folder you downloaded RedSea in]
cd RedSea
pip3 install -r requirements.txt
```

#### Windows:
1. Download [ffmpeg](https://ffmpeg.zeranoe.com/builds/)
2. Unpack the zip folder `ffmpeg-XXXXX-win64-static.zip` inside `C:\Program Files\ffmpeg\`
3. Go to `Control Panel > System and Security > System > Advanced system settings > Environment Variables ...`
4. In the Environment Variables window, click the `Path` row under the `Variable` column, then click `Edit..`
5. Click on `New` inside the `Edit environment variable` window and paste `C:\Program Files\ffmpeg\bin\`
6. Now install a stable Python 3.8 release from [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/) and remember to install the right x64 or x86 according to your PC. Make sure to check the box `Add Python 3.8 to the PATH`!

Open the CMD:

```
cd [the folder you downloaded RedSea in]
cd RedSea
pip install -r requirements.txt
```
