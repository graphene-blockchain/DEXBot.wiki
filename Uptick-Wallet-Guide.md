# 26.0 Uptick Wallet Guide

**26.1** Uptick is what DEXBot uses to encrypt/decrypt the users Graphene Active Private Keys to enable DEXBot to make trades on the Graphene DEX on the users behalf. See the [Graphene Active Key Guide here.](https://github.com/graphene-blockchain/DEXBot/wiki/Graphene-Active-Private-Key-Guide) 

https://github.com/graphene-blockchain/uptick


**26.2** The first time you launch DEXBot you will be asked to create an Uptick Wallet encryption password, which will be used to unlock DEXBot every time you close and re-launch DEXBot.

**26.2.1** Click "Unlock Wallet" on the DEXBot GUI Home Page:

<a href="https://ibb.co/Ln3Pfbz"><img src="https://i.ibb.co/kQtyFkg/dexbot-gui-homepage.png" alt="dexbot-gui-homepage" border="0"></a>

**26.2.2** The Uptick Wallet Creation Window will then appear. Write down your desired password with pen and paper and store it somewhere safe. Then type the password twice into the Uptick Wallet creation window and click "OK":

<a href="https://ibb.co/3pFxGS1"><img src="https://i.ibb.co/1rXChRZ/create-uptick-password-click-ok.png" alt="create-uptick-password-click-ok" border="0"></a>

**26.2.3** The unlocked DEXBot Dashboard will then appear:

<a href="https://ibb.co/BKt5xMZ"><img src="https://i.ibb.co/Lh8XW7t/DEXBot-logged-in-dashboard.png" alt="DEXBot-logged-in-dashboard" border="0"></a>

## **26.3** How to delete the Uptick Wallet file and start again if you can't remember your password. You'll need to re-add your Graphene Active Private Keys again. [Graphene Active Key Guide here](https://github.com/graphene-blockchain/DEXBot/wiki/Graphene-Active-Private-Key-Guide):

**26.3.1** On Windows, Press the "Windows Key" or "Search" in the bottom left corner; and type "run". Then double-click the "Run" Windows application: 

<a href="https://ibb.co/stsNbff"><img src="https://i.ibb.co/DLwvzJJ/press-the-windows-key-and-type-run.png" alt="press-the-windows-key-and-type-run" border="0"></a>

**26.3.2** Type %appdata% then click "OK":

<a href="https://imgbb.com/"><img src="https://i.ibb.co/0FKQcdP/type-appdata-then-click-ok.png" alt="type-appdata-then-click-ok" border="0"></a>

**26.3.3** This will take you to the "hidden" Roaming folder on your Windows pc:

<a href="https://ibb.co/TWJfZcM"><img src="https://i.ibb.co/KKBPY6x/this-will-take-you-to-the-hidden-Roaming-folder-of-your-windows-pc.png" alt="this-will-take-you-to-the-hidden-Roaming-folder-of-your-windows-pc" border="0"></a>

**26.3.4** Click on the "AppData" folder, and then the "local" folder inside it:

<a href="https://ibb.co/ZT0xhJG"><img src="https://i.ibb.co/9Y7Wqvc/click-appdata-then-local.png" alt="click-appdata-then-local" border="0"></a>

**26.3.5** Click into the "Fabian Schuh" Folder (Fabian Schuh is Graphene Dev "xeroc". He developed the Uptick functionality for BitShares):

<a href="https://ibb.co/LZXBNSC"><img src="https://i.ibb.co/CH34PBn/click-into-the-fabian-schuh-folder.png" alt="click-into-the-fabian-schuh-folder" border="0"></a>

**26.3.6** To delete the Uptick Wallet click through the the AppData > Fabian Schuch > bitshares folder, and delete the "bitshares.sqlite" file (it will be created again when you next run DEXBot):

<a href="https://ibb.co/2qDwhWM"><img src="https://i.ibb.co/p2tgwbK/delete-this-sqlite-file.png" alt="delete-this-sqlite-file" border="0"></a><br />

## 26.4 For Linux

**26.4.1** Here instructions to delete the uptick wallet in order to start-over for linux:

```
$ cd ~
$ find ./ -name bitshares.sqlite
$ cd ~/.local/share/bitshares/
$ rm bitshares.sqlite
```
