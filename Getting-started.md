### This might look like a lot, but it is extremely detailed.
1. Pick one of the methods which can be found on the home page, both are going to get downloaded but method 2 requires 1 extra setup process.
2. [Download all required files](https://github.com/Yazaar/StreamElements-Local-Cloudbot/raw/master/Local_SE_Cloudbot.zip)
3. Unzip the project and place the folder wherever you would like, I would not recommend removing any files.
4. if you are going to use the `.exe`, skip to step 7. Else, go ahead and install a supported python version. For example [Python 3.8.7](https://www.python.org/downloads/release/python-387/). Would not recommend using old versions of python, but if you have one installed feel free to try. Make sure to check `automatic path variables` during install.
5. Open up your console/cmd and type `python --version`, make sure that it outputs the right version.<br>
Open up your console/cmd and type `pip --version`, make sure that it outputs the right version. If not try `pip3.8 --version` instead.
6. Run `python -m pip install --upgrade pip` (do not change pip even tho it was wrong in the last step) to run an update.<br>
Open up your console/cmd inside of the downloaded project, using `dir *.txt` should output "requirements.txt".<br>
If it does, run `pip install -r requirements.txt` (or pip3.8 etc) and wait for the packages to install.
7. Run the `.exe` (method 1) or the `.py` (method 2)<br>
8. Should say that an update is required. Follow the instructions (hit y a few times).<br>
9. When the update is finished and the window has closed (after hitting enter) start LocalStreamElements once again.<br>
10. Wait for LSE to start, it should type out a website address. Something like http://localhost:80 (or an IP like 192.168.1.15 instead of localhost depending on operative system). Write it in your browser or run `website.html` which can be found next to the `.exe` and `.py`.<br>
11. Scroll down to setup and write down all Twitch and StreamElements related credentials required to launch all services. After typing and hitting save for each box hit restart on Twitch and StreamElements. Should see something like `[Chat] Connected to twitch chat USERNAME` and `[StreamElements] Authenticated!` if all credentials are correct.<br><br>
You are as well able to open up that window on any other device. To do so, open up your console/cmd and type `ipconfig` (for windows), find your IPv4. This IP is what you have to write in on your other devices browser, for example (192.168.1.7). You are as well required to write the port if you swapped from the default 80, like this: `192.168.1.7:PORT` (192.168.1.7:5500).<br><br>
Feel free to join my [discord](https://discord.gg/YTDnJUe) or send me a Discord DM (Yazaar#1779) if you have any questions, do as well look through the rest of this wiki :)