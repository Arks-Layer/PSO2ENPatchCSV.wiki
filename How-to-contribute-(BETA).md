# How to contribute (BETA)

## Common Github Terminology

**Repository**: This is where all the patch files are. Our repo (short for repository) is https://github.com/Arks-Layer/PSO2ENPatchCSV.

**Fork**: A fork is a copy of our repo that is saved under your name. Example: https://github.com/Aida-Enna/PSO2ENPatchCSV.

**Pull Request**: This is a request for us to look at your awesome translations. It shows the difference between your fork and the main repo, so we can discuss changes and stuff. (Typically called a PR for short)

**Merging**: This is what happens when your PR is approved - Your changes are brought into the main repo and will be in the next build of the patch.

If you'd like more information about how Github works, feel free to take the highly recommended tutorial here: https://guides.github.com/activities/hello-world/

## Getting started
**Quick overview of the process**: The way it works is that we have a "repository" with all the patch files in it - You make your own "fork" (version of it) and edit the fork. Once you've made your edits to your fork, you send a "pull request" (a request for us to look at your awesome translations), and then we "merge" them (put it in the main patch).

### Making Your Own Fork

This part will only have to be done once - Go to https://github.com/Arks-Layer/PSO2ENPatchCSV and click the "Fork" button in the top right.
![](http://i.imgur.com/YStxDDy.png)
This will create a copy of the repo in your name. For example, if my username was "AidasTutorialAccount", my fork would be available at https://github.com/AidasTutorialAccount/PSO2ENPatchCSV.

This fork is what you will edit in the next step.

If you are more comfortable editing local files with an editor like Notepad++, it's recommended to make a local fork as well. Click below for instructions on how to do it.

<details>
  <summary>Creating a local copy of your fork (Advanced)</summary>
  For this, we'll be using Github Desktop. This program will download a local copy of the repo to your system, and will sync the changes you make to the files with your online fork. 

1. Download it from https://desktop.github.com/
1. Once you've opened it, click "Sign into Github.com". Enter your username and password.
2. Then enter the name you'd like to be displayed, and your email.
3. On the online fork you made, click the green "Clone or download" button on the main page. Click the clipboard icon next to the text to copy it. (It should be something like "https://github.com/AidasTutorialAccount/PSO2ENPatchCSV.git").
4. In Github Desktop, click "Clone a repository" and enter the copied text for the URL box. Then hit "Clone".

Congrats, you've made a local copy of your online repo! \ o /</details>

### Finding Text To Translate/Edit

There's several different methods to edit the files. Each person prefers a different method. I'll detail the most common ones here.

**Scenario**: We've found some untranslated text in the Mother EQ! We see an untranslated NPC string in our chatlog:

```目標、さらに移動速度上昇！
目標の反応に異常を感知！
こんな力を残していたなんて……
気を付けてください！
```

We copy the first sentence from the chatlog. If it's not copy-able, you can take a picture and use some OCR programs to read it for you (or draw the characters using Google Translate). Now that we have the text, we have to find out what file it's in. 

On the PSO2 Discord (http://discord.gg/PSO2), we go to the #translations-public room and type "#jpsearch 目標、さらに移動速度上昇！".
![](http://i.imgur.com/nLgNlBZ.png)

This tells us that the text we want to translate is in the "co_046001.csv" file.

### Finding/Editing/Translating The Files

<details>
  <summary>1) Using Arks-Layer Online Editor (Easy)</summary>
  Work in progress, will be updated when it's ready.
</details>

<details>
  <summary>2) Using GitHub's Online Editor (Easy)</summary>

1. In your online fork's main page, click "Find File" and paste the file you're looking for, "co_046001.csv".
2. Click the result and you'll be taken to the file's page. For instance, this file should be in https://github.com/AidasTutorialAccount/PSO2ENPatchCSV/blob/EN/Dialogue/Mid-Mission/EP4/co_046001.csv (Replacing AidasTutorialAccount with your username)
3. Now, this file is translated, but if it were _not_, it would look like this:
```
co_046001_0010#0,"""目標、さらに移動速度上昇！"""
co_046001_0020#0,"""目標の反応に異常を感知！<br>こんな力を残していたなんて……<br>気を付けてください！"""
```
4. Click the pencil icon (![](http://i.imgur.com/skt3M7x.png)) and you'll open the Github Online Editor. You'll write your translation inbetween the triple quotes (additional formatting information is available below) like so:
```
co_046001_0010#0,"""Our target's moving further at high speeds!"""
co_046001_0020#0,"""Abnormal activity detected in the target! <br>How could it still have this much power...?!<br>Please be careful!"""
```
5. Type a short summary at the buttom, and hit Commit Changes.
6. The file will be changed with your translation. This does NOT mean it's in the patch yet! You'll need to create a PR in the next section first.
</details>

<details>
  <summary>3) Using a local copy of your fork (Advanced)</summary>
  whatever
</details>