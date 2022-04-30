# Setup in Pi
`sudo apt install nodejs`\
`sudo apt install npm`\
`sudo npm install -g npm`\
`npm install`\
Create a new file called `auth.json` and add your bot's token into it.
```
{
  "token": "BOT_TOKEN_HERE"
}
```

Here's what worked for me: Linux. Node v12.22.5


# pwbContent, pwbUser, pwbChannel, pwbTarget
objects destructured in all the functions in commands.js
```
pwbContent = {
  summon: string,
  command: string,
  body: string
}
```
```
pwbUser = {
  dkidID: integer,
  permission: integer,
  discordid: string,
  guildid: string
}
```
```
pwbChannel = {
  chID: integer,
  discordchid: string,
  guildid: string,
  limitedto: integer
}
```

