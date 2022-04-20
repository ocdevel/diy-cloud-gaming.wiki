[Original guide](https://aws.amazon.com/blogs/gametech/enabling-quest-2-ar-vr-on-ec2-with-nice-dcv/). Ignore, we're doing things different. 

We'll use 3 remoting apps instead. Remote Desktop just for Windows maintenance stuff (eg, getting everything setup); Parsec for pancake gaming (traditional games); and Virtual Desktop for VR streaming. Note, we're [not using NiceDCV](https://github.com/ocdevel/diy-cloud-gaming/wiki/Notes#nicedcv-woes)

## Pancake Games

If you're just playing Steam games, you don't need extra software - Steam has "Steam Remote Play" built in. Run it on the Windows Server, and connect to it on your home device (Mac, PC, web, mobile, etc).

If you want to play other games (GOG, Epic, etc) - use [Parsec](https://parsec.app/). If you get serious about pancake gaming, you may want Parsec anyway; there seems to be more effort on that project than on Steam Remote Play; but do your own research on latency, quality, etc.

## VR

[Update 2022-04-20] I can't get Oculus software to install anymore, it says "can't reach service oculus service" no matter what I do (restarts, repair, firewall, etc). Give [this post](https://appuals.com/fix-cant-reach-oculus-runtime-service/#:~:text=The%20error%20message%20%E2%80%9CCan't,some%20settings%20on%20your%20computer.) a shot if you wanna try figuring it out. I wonder if they've added checks in Oculus Setup to see if you're on Windows Server, to prevent personal streaming? They seem to be fighting against it, in some posts I've seen. I can still use Virtual Desktop to stream SteamVR games, which is great. Just can't play my Oculus games (Asgard's Wrath, Lone Echo, etc)

The original tutorial used Oculus Link cable. You don't need it! Virtual Desktop allows wireless remote access. NiceDCV's whole USB filter string setup is such a pain in the ass, that this fact will reduce the tech requirements of that tutorial by half.

* Download / install [Oculus](https://www.oculus.com/setup/). Logging in through Facebook is really hard in this setup, Facebook detects malicious. It puts you through an account-verify infinite loop, and will lock you out if you try that loop too much. I recommend: in Chrome, do a reset-password on Facebook. Go through the password-completion steps *on Windows Server*, not localhost (though you may need to verify some stuff on localhost). 
* Steam. Install, then inside Steam install SteamVR. 
* [Virtual Desktop Streamer App](https://www.vrdesktop.net/). Not VD from Steam library, use this website.
  * On Quest, buy/install Virtual Desktop. It's like $10.
  * Run VD Streamer on Windows, connect to it from Quest.

### Virtual Desktop Tweaks

If you experience stutter, fiddle with Virtual Desktop streaming settings Quest-side. I disabled most options (ASW, Slicing, Video Buffer, etc) and things got substantially better. If anyone has more experience here, please drop recommendations.