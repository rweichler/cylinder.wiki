**Disclaimer:** This article will **not** go into how to program your own scripts. Just how to put them on your device.

## tl;dr

For a tl;dr of this article, make a folder in `/Library/Cylinder` (e.g. `/Library/Cylinder/r333d`), and put your scripts in that folder using SCP (or iFile, MobileTerminal, or whatever). They have to have the `.lua` extension.

## Install OpenSSH

Go into Cydia, go to Search and type OpenSSH.

[[http://i.imgur.com/yNgapxw.png|width=200px]]

This is what it should look like:

[[http://i.imgur.com/LtgT0FH.png|width=200px]]

Tap Install in the top right hand corner (it says Modify in my screenshot because I already have it installed)

## Download an SFTP program

I am going to be using Cyberduck for this tutorial, but any program will work just fine, the instructions will be the same.

#### Windows

* [WinSCP](https://winscp.net/download/winscp575.zip)
* [Cyberduck](http://cyberduck.io)

#### Mac OS X

* [RBrowser](http://www.rbrowser.com/rb_download.html)
* [Cyberduck](http://cyberduck.io)

#### Linux

Lookup the `scp` command. This entire tutorial is mostly irrelevant to you.

## Connect to your phone

Open your program of choice, and click "new connection" if there is such a button (it might automatically prompt you to connect):

[[http://i.imgur.com/PCIyzcL.png]]

You should get a window that vaguely looks something like this:

[[http://i.imgur.com/SKYpLlk.png]]

I will go into each of the fields.

#### Protocol

Note the bar at the top. It must say SFTP, SSH or SCP, **NOT FTP**. If it does not, click it and choose the correct one from the drop down menu.

[[http://i.imgur.com/xCCz71c.png]]

#### Server

That is the IP address of your iPhone. In order to get this, go to Settings > WiFi and get your IP address from the (i) icon:

[[http://i.imgur.com/6esYyy3.png|width=200px]]

Your iPhone's IP address is here:

[[http://i.imgur.com/vdqBE14.png|width=200px]]

#### Port

Should be `22`.

#### Username

Put `root`.

#### Password

Put `alpine`, unless if you changed your SSH password (**YOU SHOULD ASAP! IF YOU EVER CONNECT TO PUBLIC WIFI, ANYONE CAN REMOTELY CONTROL YOUR PHONE IF THEY GUESS THAT PASSWORD.** [Tutorial here.](https://cydia.saurik.com/password.html) ).

#### Click connect

Those are all of the fields. Once you double checked them, click connect. Make sure your computer is connected to the same WiFi as your phone.

## Navigate to /Library/Cylinder

There should be a dropdown menu near the top that says something like `/var/root`. Click it and change it to `/`.

[[http://i.imgur.com/ZLKh4eh.png]]

Double click `Library`.

[[http://i.imgur.com/SQkGQlr.png]]

Double click `Cylinder`.

[[http://i.imgur.com/sYAeGSI.png]]

Your setups should look something like this:

[[http://i.imgur.com/4ugouKZ.png]]

## Create your folder

Right click somewhere and click "create folder".

[[http://i.imgur.com/Kge2ozC.png]]

Name it whatever you want, I'm choosing `blah`.

[[http://i.imgur.com/tCAmwhj.png]]

[[http://i.imgur.com/OxIz06Z.png]]

Double click that folder you just created. It should take you to an empty folder.

[[http://i.imgur.com/eBPcSeF.png]]

## Create your script

Right click somewhere and click "new file".

[[http://i.imgur.com/0vopjp4.png]]

Name it something like `Test.lua`. (NOTE: it *must* end with `.lua`)

[[http://i.imgur.com/oL7EP0L.png]]

Now you should have an empty file called `Test.lua` inside your `blah` folder.

## Edit your script

Right click on it, and click on something like "Edit". If it asks you for a program to edit it with, choose Notepad if you're on Windows, and TextEdit if you're on OS X.

[[http://i.imgur.com/HgY4A5d.png]]

You should get an empty file like this.

[[http://i.imgur.com/u7oATjw.png]]

Paste the following code in it:

```lua
return function(page, offset, screen_width, screen_height)

    local percent = offset/page.width

    page:rotate(percent*math.pi*2)
end
```

[[http://i.imgur.com/ffEqera.png]]

Click save. If you're using Cyberduck, it should say that the file was uploaded or something.

[[http://i.imgur.com/GnBGHRX.png]]

## Test it out

Go on your iPhone, go to Settings > Cylinder > Effects. You should see "Test" there.

[[http://i.imgur.com/tetIgO6.png|width=200px]]

Click it and test it out!

[[http://i.imgur.com/IjSTTVq.png|width=200px]]

If you see a red ! mark next to it when you click it, then you typed the code in wrong. Re-open Test.lua and check again.