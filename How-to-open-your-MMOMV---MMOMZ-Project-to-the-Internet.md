# How to open your MMOMV / MMOMZ Project to the Internet #

In this article, I'll show you how to upload your project to the Internet so other people can connect to it publicly.

Basically, the end product will be a public server running a Web Server and your instance of MMOMV / MMOMZ project.

Before we start, let's make sure everything is prepared:

## Step 0 : Preparation ##

To ensure less hassle, let's make sure you get the following ready first:

0. Make sure you gave the [original MMOMV / MMOMZ wiki](https://github.com/samuelcardillo/MMORPGMaker-MV/wiki) a read and know [how to deploy it locally](https://github.com/samuelcardillo/MMORPGMaker-MV/wiki/%5BMakers%5D-Setup-your-project), as I won't repeat it below.
1. Your finished / BETA MMOMV/MMOMZ project. (Note that each time you update the project, you need to export it again and copy/overwrite everything on your server)
2. A working computer that is online 24/7, you can achieve this in multiple ways, such as on your own computer (You'll need to do Port Forwarding, as this is different for each router brand and I'm not a psychic, I'll just leave it here and let you do Google Search.), using a VPS (stands for Virtual Private Server, more details later on.), or using a cloud service like AWS (which is similar to the VPS option).
3. (Optional but Recommended)A domain name, you can get domain names from companies such as [Moniker](https://www.moniker.com/) or [GoDaddy](https://godaddy.com)  for a price, or there are free ones to grab from [dot.tk](http://www.dot.tk/), do notice that free domain names has their flaws though.

## Step 1 : Setting up your VPS ##
Firstly, let's get you a computer that'll be online 24/7, besides Port Forwarding, the sure-fire way of doing that is to get a VPS.

For all purposes, we'll be going with a Windows VPS + IIS for this guide.

#### Why Windows VPS + IIS?####
Sure, if you actually go search for VPS, you may notice that they provides Linux VPS by default, and there would be lots of articles telling you why Linux is better (and cheaper). However, in this case, you may not be that savvy on running a VPS (or you probably don't need this guide) and I'm here just providing you with a way that most will find familiar and works. 

As for the IIS part: Sure, Ngnix and Apache will also work on that regard as a Web Server, but again, everything in IIS can be configured through a Graphic Interface, plus, it comes with Windows Server so why not.

### Step 1.1 Getting VPS Ready ###
You can get VPS from various hosting companies such as [Vultr](https://www.vultr.com/), [Digital Ocean](https://www.digitalocean.com/), [Hostwinds](https://www.hostwinds.com/10431-7.html) and if you plan to mainly serve Chinese / Asian users then [HostDare](https://manage.hostdare.com/aff.php?aff=2199) is also a good option. 

Make sure you get a Windows VPS with **at least 4G of memory** and Windows Server 2016+, after all kinds of tests, in my opinion this is the least amount of memory needed to ensure everything runs smoothly.

After you setting up everything (and paid for it), you'll receive an IP from your host company, you'll also get the root password from them, if not, check the control panels for the default Admin/root password. **now go to your MMOMV/MMOMZ project, in the plugin's parameters, change the IP address to the IP you received, then export your game, zip it up.**

![](https://998.4242420.com/images/2021/05/23/1.png)

### Step 1.2 Making sure everything is there... ###
Now, open your Start Menu, and search for "Remote Desktop Connection", 

![](https://998.4242420.com/images/2021/05/23/2.png)

open the app and punch in your IP received from the host company, click connect and you'll be asked for a Username / Password, username would mostly be ``Administrator`` and again password will either be included in the IP information, or located in your Host Company's control panels.

After you successfully connect, you'll see a desktop not unlike your own, probably with a window called ``"Server Manager"`` open for you, now, the first thing to do, is to check if IIS is installed, go to the server's start menu, and search if there's something called "``Internet Information Services (IIS) Manager``" and if there's not, it's time to install it, just google ``Install IIS Windows Server`` if you have any question on that.

Then, let's ensure everything needed to run your MMOMV/MMOMZ project are there as well, refer back to the original wiki, we'll need these:
1. [NodeJS](https://nodejs.org/en/)
2. [RethinkDB](https://download.rethinkdb.com/repository/raw/windows/rethinkdb-2.3.6.zip)

And while we're at it, get your prior zipped file on the server (like, upload it to MEGA and then download it on the server and such).

### Step 1.3 Setting up IIS Server ###
Now, you should able to see ``Internet Information Services (IIS) Manager`` in the Start Menu, so launch it, you'll see this:

![](https://998.4242420.com/images/2021/05/23/3.png)

And if you click on ``Default Web Site``, on the right sidebar, there will be an option called ``Browse *:80 (http)``, click on that, the Internet Browser will be open and show this page (It may look slightly different based on your Windows / IIS version, but the important thing is that it'll show a page):

![](https://998.4242420.com/images/2021/05/23/4.png)

Now, on your own computer, type in your server's IP in your browser's address bar, and you'll see the same page.

![](https://998.4242420.com/images/2021/05/23/5.png)

If you're getting any kind of errors in this step, contact your Host company and tell them that outside sources can't connect to your VPS and have they look into it.


#### And here we can do it quick and dirty...####
While it's **not** the best practice to do so, but if you're bent that you want your project to run ASAP, and will not use your root domain name for other purposes, then do the next and skip the next section:

1. In IIS Manager, with the left highlighting ``Default Web Site``, click ``Browse`` on the right-hand sidebar.
2. A File Manager window would open.
3. Delete ``iisstart.htm`` there.
4. Then, unzip your project and make sure that ``index.html`` is in that folder.
5. Run the other MMOMV/MMOMZ components following the original wiki page's directions.
6. When you refresh the prior page, your game should be ready! **We're done!** Now skip the next section and continue.

## Step 2 : Setting up your Game Website ##
Now let's go over some IIS basics:
In IIS, you can set up multiple ``Website``s and let they point into different folder, IP Address, Port and domain names. for example, you can have your game at ``examplegame.com`` and your forum for the game at ``forum.examplegame.com`` and have the files of your game and forums at two different locations on the hard drive.

In this step, we'll create a new website and use it for our game only and point it to a new folder we created for the game.

### Step 2.1 Setting up new website 
In IIS Manager, right-click on the ``sites`` folder, then choose ``Add Website``, you'll see something like this:

![](https://998.4242420.com/images/2021/05/23/6.png)

Give it a name, and point it to a physical path by clicking on the ``...`` button and assign it a folder/new folder. 

Then below that, you can assign it an IP and/or port, or leave it as ``(all unassigned)`` with port 80 then give it a domain name.

*NOTE: If you leave it with your IP Address or (unassigned) without giving a domain name, remember to disable the Default Web Site by right click on it on the left and select ``Manage Website`` -> ``Stop``, or you'll run into binding conflict errors.*

Afterwards, click Ok, you should see your new website popping up on the left, click on it, and choose ``Explore`` on the right side. Then unzip everything from your project into the folder and make sure ``index.html`` is there. After you have done that, Run the other MMOMV/MMOMZ components (the node.js file and RethinkDB) following the original wiki page's directions, your game should work at the IP address/port you set up in the prior New Website step.

And we're done! If you want a domain name set up, continue reading, or you can skip below to the FAQ/Troubleshooting Section.


## Step 3 : Setting up your Domain Name (Optional but Recommended)##
While a domain name isn't essential, it's recommended so people will have an easier way to remember how to get to your game, and to hide your VPS IP.

### Step 2.1 Over at the Domain Company side 

You can purchase/get a domain name from any of the Domain name companies, some of them listed above. 

Remember *not* to accept any of the other offers (website, email, etc), just a domain name would be okay (you may consider domain privacy though). 

After that, get into your Domain Company's control panel, and find a config usually called ``DNS Zone Records``. It'll look like something like this:

![](https://998.4242420.com/images/2021/05/23/7.png)

What you'll need to do, is to edit/add an A record, pointing it to your VPS IP:
- If you intend people to visit your game by the root domain, i.e. ``examplegame.com``, then you should edit the A record with the ``@`` name and point it to your VPS IP.
- If you intend people to visit your game by a subdomain, i.e. ``game.examplegame.com``, then you should add an A record, with the name ``game``, and point it to your VPS IP. 

*Note that the changes will take 0~48 hours to fully take effect globally.*

### Step 2.2 Over on your VPS 
In IIS Manager, click on the website that hosts your game, on the right, choose the option ```Bindings...```, you'll see a window like this:

![](https://998.4242420.com/images/2021/05/23/8.png)

Click on the ``Add`` Button, and in the Hostname field, put in the domain you intended to use from earlier, then click okay, then close again to close the Site Binding Window. 

After the domain changes take effect, you'll be able to access the game from your domain name,** We're Done!** If you run into any problems, read on, else **I wish you the best of luck on your game development!**

## Common Problems/Solutions 
###Q1: My game is not working!

Okay, calm down first.
How is the game not working?

#### Q1.1: People can't get to the game login screen!

What you need to do, is to first check if something is wrong on the server, on the server, in IIS manager, navigate to your game website, then on the right, click ``Browse <IP>/<Domain Name>:80`` option (you may have multiple such options, click the option that corresponding to how you normally want people to access the server.)

##### I see a "Not Resolved" Error! 

Something is wrong with your Domain Name settings, usually on the hosting company side, check if the A record is there, and the entry matches your VPS IP, if your VPS comes with multiple IPs, note that the IP must match or have your Bindings set to ``(unassigned)``.

##### I see a HTTP 500.1 Error! / Error page is complaining about some permission problem!

Something is wrong with the Permission settings, in other words, IIS can't read/write your game website, to solve that, do this:
1. On the right-hand sidebar, choose the option ``Edit Permissions...``
2. Folder Properties window should be open, check off the Read-Only checkbox, if it's checked, then navigate to the ``Security`` tab.
3. There, click on the ``edit`` button.
4. In the window that appears, click on ``Add`` Button
5. In the window that appears, in the Enter Object Names field, type in ``IUSR``, then click on the ``Check Name`` button.
6. If everything is right, the name will become underlined, now click ``OK`` button to return to the last window.
7. In the window, there should be an new entry called ``IUSR``, click on the entry and in the Permission area, give it Full Control Allow, then click OK.
8. Click OK again to exit the Folder Properties window.

The problem would be solved.

##### I see a HTTP 500.19 Error! / Error page is complaining about some config data problem!

Something is wrong with the hidden config file ``web.config`` in your website, Redo from the entire Step 2 with a newly created folder will solve this.

##### I see other errors!

Post it in the Discord Server and I'll see what I can do from there.

#### Q1.2: People can get to the game login screen, but when they log in they see a black screen!

Right click on the screen then Inspect Elements, see what the error is coming up, you may have wrong configs in your plugin parameters, or if you encrypted the game, some extensions may not be recognized by the server.

##### Configure Server MIME Types

In the case where your server is not recognizing the file ( a tellsign is that the file is reported as 404 while you're sure it's on the server), you need to manually set up the MIME Type so the server will recognize them.

Go to IIS Manager, click into your Website on the left, then in the middle, find the icon labeled with ``MIME Types`` and double click on it, you'll see something like this:

![](https://998.4242420.com/images/2021/05/23/9.png)

Give the list a browse and see if there are any extension types that are missing, then add them using the ``Add...`` option on the right, it'll ask for an extension name and a MIME Type, the rule of thumb is this:

If it's Map Data or Database Data (JSON files), give it ``application/json``.
If it's an encrypted image, give it ``image/png``.
If it's encrypted audio, give it ``video/ogg`` or ``audio/mpeg`` or ``audio/midi``, based on their original format.
If it's a text file, give it ``text/plain``.
If it's anything else, (i.e. if you used Ink plugins and have ink scripts), give it ``application/octet-stream``.

Apply the changes then restart the server (using the option on the right-hand side). 

### Q2: How do I update the game?

1. Export your game again, make sure that the plugin parameter with the IP is your VPS IP.
2. Zip it and upload it to the server.
3. in IIS Manager, click on your game website, choose ``Browse``, then unzip the contents into it, overwrite everything, again, make sure ``index.html`` is there.

Each time your game is updated, you need to do this again.

### Q3: Honestly, how to do all this with Linux VPS?

Eh, I still think if you're able to handle Linux VPS, you shouldn't need this guide... Eh, whatever:
1. Setting Node.js and RethinkDB up.
2. Setting Nginx up, create a new virtual dictionary pointing to a new folder.
3. ``get`` your exported game package, unzip the contents to that folder
4. Configure the Nginx settings with sites, domain names, etc.
5. run the MMO js, run RethinkDB, everything should be fine.

### Q4: Honestly, how to do all this with Port Forwarding?

Again, I'm not a psychic, so the best I can do is [this](https://lmgtfy.app/?q=Port+Forwarding), then you'll be on your own, get XAMPP and make it work then get your game in there or something.

### Q5: Now I have a domain name set up, do I need to update the plugin parameters so it uses my domain name?

No, this would be not necessary.

### Other Questions?

Join the MMOMV Discord Group, there ought to be someone that can help you.

## And We're done, for now. 
**I wish you good luck on your game development!**