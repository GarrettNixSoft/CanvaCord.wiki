## Install Java

If you don't have an up-to-date version of Java installed, you'll need to get one before using CanvaCord (CanvaCord requires at least Java 19 as of writing this). You can get Java 20 [here](https://adoptium.net/temurin/releases/?version=20).

To verify that Java is properly installed so that CanvaCord can run, run the command `java -version` from your command line. If the version printed is 19 or greater, CanvaCord will run.

## Download CanvaCord

To get started, find the latest release from the Releases page and download the option for your system. Extract the contents to find the executable to run CanvaCord. You can move this executable wherever on your system you want CanvaCord to live -- it'll place all of the files it needs in the folder where it's run from. If you want/need to move it in the future, just move the whole directory it's in.

## Prepare Your Accounts

In order to set up CanvaCord, you'll need 5 things:

1. The URL for your institution's Canvas platform
2. Your Canvas user ID
3. An Access Token for your Canvas Account
4. A Discord Bot with a Bot Token
5. A Discord Server for the Bot to join

### Your Canvas URL

The URL for your institution's Canvas platform is just the address you see in at the top of your browser, ending with "instructure.com".

### Finding Your Canvas User ID

Your Canvas user ID is the ID for your user account. One way of finding your is to go to Canvas, and navigate to any of your courses. From there, go to the **People** tab, and find your name in the list. Click on your name, and your user ID will appear at the end of the address at the top of your browser.

### Creating a Canvas Access Token

To get an Access Token for your Canvas Account, log into Canvas and navigate to your account settings page. Scroll down to the **Approved Integrations** section and click the **+ New Access Token** button to generate a new token. Copy and paste this token somewhere safe -- Canvas won't show it to you again after you close the dialog, and using that token is equivalent to being logged in to your Canvas account with your username and password. (Don't share it with anyone, especially anyone you don't trust!)

### Creating a Discord Bot

To create a Discord Bot, go to the [Discord Developer Portal](https://discord.com/developers/applications) and create a **New Application.** Give it a name (such as CanvaCord) and upload a profile picture if you want. Then navigate to the Bot tab (found on the left) and click **Reset Token.** (You may be prompted to authenticate to do this.) Again, copy and paste this somewhere safe.

### Inviting the Bot to your Discord Server

Lastly, create a Discord Server, or choose an existing one you have Admin privileges in, to invite your new Discord Bot to. You can use the [Discord Permissions Calculator](https://discordapi.com/permissions.html) to generate an invite link for your Bot -- you only need to check the Administrator box and paste your bot's Client ID (found on the bot's application page in the Developer Portal) to generate the link.

### Run CanvaCord

Once all of these are set up, you can run CanvaCord and provide it with your information. To start CanvaCord, run the following command from your command line in the directory where your CanvaCord JAR file is located: `java -jar [name]` (where [name] is the exact file name of the JAR file).

CanvaCord will first verify that it can access both your Canvas information and your Discord server, then if there are no problems, it will launch.