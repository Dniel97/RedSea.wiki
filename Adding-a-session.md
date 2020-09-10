Choose a session
----------------

Before you choose a session read the wiki page [Technical Info](https://github.com/Dniel97/RedSea/wiki/Technical-info#client-ids-provided-by-default) to see which sessions support which codecs/fomrats.

### Mobile

Note: Currently, mobile login is broken due to a recent change server-side on Tidal's end to validate reCAPTCHA responses finally. As a workaround we use a desktop `oAuthAccessToken`, `oAuthRefreshToken` and the `apiToken`.

#### Get values from Windows:
Open File-Explorer and go to `%AppData%\Roaming\TIDAL\logs\` or `C:\Users\[your username]\AppData\Roaming\TIDAL\logs\` and open the file `app.log` with any notepad (Notepad++ preferred). Scroll to the bottom of the file and then search for the `[info] - Session was changed` line. After this line you'll find `apiToken`, `oAuthAccessToken` and `oAuthRefreshToken`, copy these three values without the `"`.

#### Get values from MacOS:
Open Finder and go to `/Users/[your username]/Library/Logs/TIDAL` and open the file `app.log` with any notepad (Visual Studio Code preferred). Scroll to the bottom of the file and then search for the `[info] - Session was changed` line. After this line you'll find `apiToken`, `oAuthAccessToken` and `oAuthRefreshToken`, copy these three values without the `"`.

#### Enter the values in RedSea

After obtaining all the three required values, you can create a mobile session (yes with desktop tokens).
```
python redsea.py auth add
```

Choose the method `m` to add a mobile session, after that you are prompted with:
```
Do you want to enter your access_token, refresh_token and client_id [y/N]?
``` 
You enter `y` and now you enter the `oAuthAccessToken`, `oRefreshToken` and `apiToken` in the following order and without the `"`. After you entered the required values you can give it a name like `mobile` or anything you like. If these values are all correct you'll get a working mobile (with desktop tokens) session.


### TV

```
python redsea.py auth add
```
Choose the method `t` to add a TV session and give it a name like `tv` or anything you like. After that you are prompted with:
```
Go to https://link.tidal.com/XXXXX and log in or sign up to TIDAL.
```
Open you preferred web browser and open https://link.tidal.com/XXXXX and simply login using your Tidal account or just open [https://link.tidal.com/](https://link.tidal.com/) login using you Tidal account and enter the 5 digit code you got from RedSea.

### Desktop

```
python redsea.py auth add
```
Choose the method `d` to add a desktop session and enter your `Username: ` and `Password: ` after that you give it a name like `desktop` or anything you want to name it.