# What is Educational-teams-bot ?

This project is a tool designed to help students and teachers that are using teams as their primary communication software. <br>
Its main goal is to avoid repetitive interaction between a teacher and a student by keeping traces of exchanges.

When asking a question while mentioning the bot, it will look for occurrences of a similar one in it's knowledge base. It some similarities are found then the answer associated will be returned.


# Installing Educational-teams-bot - Quick Start Guide

In order to install and configure this solution, you will need the following : 
* Access to an Office365 Tenant (The one for your organization)
* You must be the owner of the tenant or have admins rights
* You must have an active Azure Subscription

Since this solution is supposed to be used primarily on a Azure environment we can use ARM template to deploy every component.

## Step 1 - Fork

Due to the fact that we dont like you all, you probably dont have any rights on our repositories. But fear not you can always fork our repositories so that you can make changes to the code. <br>

That means that you should fork, it will be usefull in order to change the configurations and add many cool features.


## Step 2 - Press the button

You can get started by simply pressing the following button. You will be redirected to Azure where you will be asked to authenticate to your tenant. <br>


[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FBourdreuxC%2FDocumentations%2Fmain%2Farm_deploy_ressources.json)

## Step 3 - Configure you installation.

The redirection will bring you to Azure where the ARM template will be loaded and ready to use. <br>
The interface should look like this :

![image](https://user-images.githubusercontent.com/53304520/174060616-f0da69b1-df3c-4deb-86c8-0b23529fc071.png)

The first step will be be to select the subscription you want to use for this solution. <br>
Then select the resource group you want to use for your applications or create a new one.

If there is no subscription available, try to add a new one through the [portal](https://portal.azure.com/#view/Microsoft_Azure_Billing/CatalogBlade/appId/AddSubscriptionButton)
<br>

If the ARM template is correct (and it is) each parameter should be self-explained for a better understanding of the configuration you can provide.

## Step 4 - The fun part (not)

Now that you deployed all resources you should have 3 major elements that are crucial for the system to work. <br>
Each repo has it's own Wiki page that will explain its configurations.

## Step 5 - Configure the bot

## Step 6 - Add the bot to Teams

To add a bot on Teams, you will need a manifest. You can find an example [here](https://github.com/BourdreuxC/Documentations/blob/main/manifest.json).

It will contains basic information like name, company, description, icons, but also tabs and bots configuration. A list of permissions of the bot can also be found. This list will be displayed on the bot on Teams so do not forget one.

The images have to be stored at the same level as the manifest.json file in a folder. Once the manifest is created and all files are present in a folder, create a ZIP archive that will contain all those files.

When the archive is done, go on the [Teams administration panel](https://admin.teams.microsoft.com/policies/manage-apps) and upload a new app. If you search for it after the upload, you will have access to a lot of information that were defined in the manifest. If there are delegated permissions, it will be asked to manage rights of the app registration of the bot.

Once all those steps are done, go on your Teams organization, into the "Applications" tab and you will find the bot. The last step is to add it to the desired teams and you will be able to interact with it.

## Step 7 - Interact with the bot

To interact with the bot, there will be some conditions. Firstly, check if it is well added to your team by trying to ping it with @BotName. If it works, you will be able to question him about any subject. 

To do this, you will need to ping the bot and precise a tag in your message (e.g. "Hey @BotName, how to make dependency injection in #csharp ?").

If he has an answer to this question with this tag, he will return it. If it does not have the answer, he will try to ping a qualified speaker with the same tag. If it does not find any response, it will return a default message.