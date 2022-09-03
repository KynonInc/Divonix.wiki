### Divonix Installation walkthrough video [here](https://www.youtube.com/watch?v=EPxOcAFNSi0).

# How to create a Bot thru Discord Developers Portal.

> In order to create a bot you must be logged in to your Discord account if needed.

To begin, visit the following page https://discord.com/developers/applications. At the upper right corner of your screen you will be able to see a blue button that says "New Application", head over and click on it. You will be provided with a box to enter a name (Can be any name) for your application. Make sure to also agree with Discord's Developer Terms of Service and Developer Policy, after agreeing press the blue button that says "Create".

![image](https://user-images.githubusercontent.com/81579850/188270270-c25f75f3-22ce-4c4b-bc5f-41105219dc53.png)

Now that you are in your application's dashboard, you are going to navigate over to the left side of your screen and click on the "Bot" category. Afterwards press the blue button that says "Add Bot". A box will show to clarify that you want to give a visible life of your application on Discord, press the blue button that says "Yes, do it!".


![image](https://user-images.githubusercontent.com/81579850/188270485-fe58e84a-afa0-48e6-8215-954f3d6873bc.png)


Just bellow the following page, enable all Privileged Gateway Intents. This will allow your bot to have more functionality and allow you to do more than before.


![image](https://user-images.githubusercontent.com/81579850/188270663-7900b3d7-476b-4faf-9470-dacb7b2fbeb2.png)

# How to use your Bot with Divonix's core.

In the "Bot" category, inside the Build-A-Bot section you are going to see a blue button that says "Reset Token". A box will show up to clarify that your bot will stop working with the previous token you've used. In this case we want to copy one for the first time, press the blue button that says "Yes, do it!".

![image](https://user-images.githubusercontent.com/81579850/188270919-d7663a5b-3735-4478-b235-9a7ae683aed3.png)


> Warning: Do not share your token with anyone, others will be able to access your bot without your concern.

Copy the 32 Character long token and paste it into your ``config.yml`` which is automatically created upon running the Divonix Bot core for the first time.


```yml
bot-token: your-discord-bot's-token-here
```

# How to add your Bot to your Discord server.

Head over to the left side of your screen and click on the "OAuth2" category, there will be a dropdown in which you are going to press on "URL Generator". Check the following boxes ``bot`` and ``applications.commands``.

> You could check more if needed to.

You must also check the needed bot permissions bellow, it's recommended just to check ``Administrator`` as it grants all permissions to your bot. Afterwards copy the generated URL bellow and paste it into your web browser.
