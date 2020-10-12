Before you choose a session read the wiki page [Technical Info](https://github.com/Dniel97/RedSea/wiki/Technical-info#client-ids-provided-by-default) to see which sessions support which codecs/fomrats.

## Mobile

Note: After the new commit [71d27663dd](https://github.com/Dniel97/RedSea/commit/71d27663dd9d91eef7704c89245839f2d36b8d54) the mobile login is functional again (Doesn't work on Termux)! If you want, you can still use a desktop `oAuthAccessToken`, `oAuthRefreshToken` and the `apiToken` for the login, see [Token method](https://github.com/Dniel97/RedSea/wiki/Adding-a-session#token-method).

### New Method

Create a new session with the command:

```shell
python redsea.py auth add
```

Choose the method `m` to add a mobile session, after that you are prompted with:
```shell
Do you want to enter your access_token, refresh_token and client_id [y/N]?
``` 
After enter `n` you need to enter your `Username: ` and `Password: ` after that you give it a name like `mobile` or anything you want to name it. Now is the critical part: `Opening reCAPTCHA check...` appears in the terminal and a windows opens where you have to wait until it closes automatically (DO NOT CLOSE IT MANUALLY!). Now you'll see a `reCAPTCHA v3 score:` from 0.0 to 1.0, you'll need at least a score of 0.5 or higher to be able to login. If your score is lower than 0.5 you need to try again later. After you received a score 0.5 or higher your session is added and you can start using it!


### Token Method

#### Get values from Windows:
Open File-Explorer and go to `%AppData%\Roaming\TIDAL\logs\` or `C:\Users\[your username]\AppData\Roaming\TIDAL\logs\` and open the file `app.log` with any notepad (Notepad++ preferred). Scroll to the bottom of the file and then search for the `[info] - Session was changed` line. After this line you'll find `apiToken`, `oAuthAccessToken` and `oAuthRefreshToken`, copy these three values without the `"`.

#### Get values from MacOS:
Open Finder and go to `/Users/[your username]/Library/Logs/TIDAL` and open the file `app.log` with any notepad (Visual Studio Code preferred). Scroll to the bottom of the file and then search for the `[info] - Session was changed` line. After this line you'll find `apiToken`, `oAuthAccessToken` and `oAuthRefreshToken`, copy these three values without the `"`.

#### Enter the values in RedSea

After obtaining all the three required values, you can create a mobile session (yes with desktop tokens).
```shell
python redsea.py auth add
```

Choose the method `m` to add a mobile session, after that you are prompted with:
```shell
Do you want to enter your access_token, refresh_token and client_id [y/N]?
``` 
You enter `y` and now you enter the `oAuthAccessToken`, `oRefreshToken` and `apiToken` in the following order and without the `"`. After you entered the required values you can give it a name like `mobile` or anything you like. If these values are all correct you'll get a working mobile (with desktop tokens) session.


## TV

```shell
python redsea.py auth add
```
Choose the method `t` to add a TV session and give it a name like `tv` or anything you like. After that you are prompted with:
```shell
Go to https://link.tidal.com/XXXXX and log in or sign up to TIDAL.
```
Open you preferred web browser and open https://link.tidal.com/XXXXX and simply login using your Tidal account or just open [https://link.tidal.com/](https://link.tidal.com/) login using you Tidal account and enter the 5 digit code you got from RedSea.

## Desktop

```shell
python redsea.py auth add
```
Choose the method `d` to add a desktop session and enter your `Username: ` and `Password: ` after that you give it a name like `desktop` or anything you want to name it.