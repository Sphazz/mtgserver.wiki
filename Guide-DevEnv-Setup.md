> **NOTE:** This is a copied entry from an [archive](https://web.archive.org/web/20201117142017/https://github.com/ModTheGalaxy/mtgserver/wiki) of the mtgserver and was not written by me, some directions may be out of date, others may not work. Mtgserver is archived and the source code far behind that of SWGEmu's latest releases.

### Development Environment Setup
Requirements:
```
VirtualBox
MtGServer VM download
```

Open virtualBox and select "import appliance" from the file menu.

![](https://i.imgur.com/67SCGsW.png)


Navigate to where you save the MtGServer download and select the file. Click next and select "Include all network adapter MAC addresses". It's good to get into the habit of selecting this as it save having to keep changing the IP address in your client if you add a new VM. Click Import.

![](https://i.imgur.com/W6UrDCF.png)

When the import has finished, the VM will be shown in the left hand pane. Right click on the VM and select settings. Adjust the settings for your computer. Memory allocation, cores etc. Just make sure the invalid settings icon is not displayed at the bottom of the box, if it is fix any problems and continue. When finished, click OK. You can double click the VM to start it.

![](https://i.imgur.com/Eer2jiu.png)

You should then see the VM desktop.

![](https://i.imgur.com/eATIlUh.png)

We just need to do a couple of things before we can load the server code.

First in the terminal window that opened, type:

`sudo apt-get update` and enter.

This will update the package lists for new and existing programs. Google it if you want to know more, but its good to get any new security updates etc. When updated, your now going to upgrade to the latest versions. So type.

`sudo apt-get upgrade` and enter.

You will now see the upgrade process start. Accept where necessary let it finish. It should only take a short while.

![](https://i.imgur.com/NpzFBQO.png)

Ok, thats the housekeeping done, now we can move on to actually installing the server code and the dependencies.

In a web browser, navigate to [https://github.com/ModTheGalaxy/DevEnv](https://github.com/ModTheGalaxy/DevEnv)

I've taken Scurby and Lordkators scripts and edited them for the MtGServer. Full instructions are on the front page, but we'll continue here.

About halfway down the read me is a long chain of commands. Highlight and copy this and then paste it into your terminal window.

![](https://i.imgur.com/BmDZSBO.png)

It may start automatically, thats fine if it does. It will download a few packages and clone the DevEnv repo into the VM. When finished type `cd ~/DevEnv/bin` and enter.

Now type `./reqd` and enter.

![](https://i.imgur.com/jpjNlSp.png)

Again answer `Y` and accept where necessary, the installation of the required dependency packages will start and you can just let it do it's thing.

When finished type `./setup` and enter.

![](https://i.imgur.com/Zqseb5b.png)

It will now start to clone the MtGServer repo to the VM.

When the clone has finished, it will ask you for a password for the SQL database, enter `123456`

![](https://i.imgur.com/FSBpLJ3.png)

You may be asked for the sudo password first (depending on how much time has elapsed since the start), which is also `123456`, so you'll either enter it two or three times.

When setup, you should now get the message to build the server.

![](https://i.imgur.com/fQulMjO.png)

Accept and you will see the build process start. It will appear to freeze as it clones the PublicEngine repo, this if fine as there is no progress counter and should take a couple of minutes or so.

![](https://i.imgur.com/3tnNyRe.png)

The build process will continue after the engine clone and should take about 30-60 mins depending on the speed of you computer.

Now would be a good time to copy the tre files into the VM. I have set up a shared folder to use if you wish, or you can do it however you like.

If you make a folder on your C drive and call it `vmshare` you can copy your tre files into here. To access it from the VM, open a new terminal and type `sudo mount -t vboxsf vmshare ~/share/` and enter.

![](https://i.imgur.com/2l4CDX4.png)

![](https://i.imgur.com/RFXLNFi.png)

In the VM file explorer, you will see a new folder at the bottom of the list `/share`. Click and you can drag your tre files to the `/workspace/tre folder`. If you do this before the server has finished building, it will automatically start the server one the build has finished.

![](https://i.imgur.com/i5ImcNr.png)

One the server has started, let it build all the navmeshes, then save and stop the server.either type shutdown in the console, ctrl-C. shutdown is the safer method of the two.

Now one final thing before the server is ready for use. Setup MySQL.

**MySQL Setup**

To set up MySQL Workbench, open a new terminal window and use the following commands.

`sudo mysql -u root`
`use mysql;`
`UPDATE user SET password=PASSWORD("12345678") WHERE User='root';`
`UPDATE user SET plugin='mysql_native_password' WHERE User='root';`
`FLUSH PRIVILEGES;`
`exit;`

![](https://i.imgur.com/D8IvcKU.png)

You can now click the workbench icon on the VM desktop.

Click the `Local Instance 3306` box on the left and enter `12345678` for the password.

![](https://i.imgur.com/i8sMAc3.png)

Click continue anyway and the app will open. Expand the `swgemu` tab on the bottom left hand side.

Highlight the galaxy tab, hover the mouse over it and click the table icon. you will see the default settings for the server. You'll need to change this for your ip address and the server name if you wish to.

![](https://i.imgur.com/hc8vd9N.png)

Change the IP to the local IP in the right hand conky window, mine was 192.168.1.226 yours may be different.

![](https://i.imgur.com/ph4YnON.png)

![](https://i.imgur.com/hwgm0AA.png)

![](https://i.imgur.com/DuJleTo.png)

To edit the admin level of an account, select the account table icon in the schema window.

![](https://i.imgur.com/An2WosU.png)

Now in the row for your account, change the number in the `admin_level` column to 15.

![](https://i.imgur.com/fzxmcFF.png)

Click apply, apply and close. Reboot VM.

In the terminal that opens, type `./core3` and enter.

Congratulations, you should now have a working MtGServer.

If you prefer using the console, a command line version for setting up MySQL can be found [here.](https://github.com/Sphazz/mtgserver/wiki/Guide-MySQL-Setup---Command-Line)