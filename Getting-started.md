### This might look like a lot, but it is extremely detailed.
1. Pick one of the methods which can be found on the home page, both are going to get downloaded but method 2 requires 1 extra setup process.

2. [Download all required files](https://github.com/Yazaar/StreamElements-Local-Cloudbot/raw/master/Local_SE_Cloudbot.zip)

3. Unzip the project and place the folder wherever you would like, I would not recommend removing any files.

4. if you are going to use the `.exe`, skip to step 8 (not recommended).
Else, go ahead and install a supported python version. For example [Python 3.8.7](https://www.python.org/downloads/release/python-387/). Would not recommend using old versions of python, but if you have one installed feel free to try. Make sure to check `automatic path variables` during install.

5. Open up your console/cmd and type `python --version`, make sure that it outputs the right version.

6. Run `python -m pip install --upgrade pip` (do not change pip even though it was wrong in the last step) to run an update.

7. I would recommend using something like virtualenv (for a python environment) but this is no requirement
Install virtualenv: `python -m pip install virtualenv`
Create virtualenv: `virtualenv LSE` (run inside of the LSE project folder)
Enable virtualenv (windows, cmd): `LSE\Scripts\activate.bat`
Enable virtualenv (windows, powershell): `LSE\Scripts\activate.ps1`

7. Open up your console/cmd inside of the downloaded project, using `dir *.txt` should output "requirements.txt".
**Make sure to enable your environment if you use one**
If it does, run `python -m pip install -r requirements.txt` (or pip3.8 etc) and wait for the packages to install.

8. Run the `.exe` (method 1) or the `.py` (method 2, **enable your environment if you use one**)

9. Should say that an update is required. Follow the instructions (hit y a few times).

10. When the update is finished and the window has closed (after hitting enter) start LocalStreamElements once again.

11. Wait for LSE to start, it should type out a website address. Something like http://localhost:80 (or an IP like 192.168.1.15 instead of localhost depending on the operative system). Write it in your browser or run `website.html` which can be found next to the `.exe` and `.py`.

12. Scroll down to setup and write down all Twitch and StreamElements related credentials required to launch all services. After typing and hitting save for each box hit restart on Twitch and StreamElements. Should see something like `[Chat] Connected to twitch chat USERNAME` and `[StreamElements] Authenticated!` if all credentials are correct.

You are as well able to open up that window on any other device. To do so, open up your console/cmd and type `ipconfig` (for windows), find your IPv4. This IP is what you have to write in on your other devices browser, for example (192.168.1.7). You are as well required to write the port if you swapped from the default 80, like this: `192.168.1.7:PORT` (192.168.1.7:5500).

Feel free to join my [discord](https://discord.gg/YTDnJUe) and send me a Discord DM (Yazaar#1779) if you have any questions, do as well look through the rest of this wiki :)