To put it simply, I just need a place to put all of our json, for when we push out our new rules via discord webhooks.

# How Webhooks Work 
_(A simple walk through, for my fellow staff members)_

Webhooks are essentially taking json(the language you have to use to prettify this), and passing it through Discord.
I use postman to achieve this, it's free.

https://imgur.com/a/4GhLBGm

Here is a sample, and I will go through the red boxes from top to bottom. (The red line is me removing our webhook url)

### Red Box 1: POST:
This is where you put the destination of your code. NOTE: this is extremely crucial, this is a discordapp.com link, and each link is different depending on where you want this to go. 
This means that each channel has it's own destination url.

_One thing to note, Postman's default setting for this section will probably be "GET", a get is just a "read", meaning if you were to use get for this, no changes to the channel you are working in will be impacted._

### Body:
This needs to be selected, so you know where to put your json, this is directly connected to the 3rd red box **JSON**
This has to be set as json, as that is what Discord webhooks accepts when you format this stuff, and want to make beautiful posts like this.

### 4th Red Box
This is just where your code goes, json can be quite finnicky, but here are some helpful links.

* Play around with json yourself in real time: https://leovoel.github.io/embed-visualizer/
* Discord webhook official documentation: https://support.discordapp.com/hc/en-us/articles/228383668-Intro-to-Webhooks
* More detailed resource: https://birdie0.github.io/discord-webhooks-guide/services/ifttt.html