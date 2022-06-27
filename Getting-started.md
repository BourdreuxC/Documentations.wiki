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

Now that you deployed all resources you should have 3 major elements that are crutial for the system to work. <br>
Each repo has it's own Wiki page that will explain its configurations.

## Step 5 - Configure the bot

## Step 6 - Add the bot to teams

To add a bot on Teams, you must access the [developer portal](https://dev.teams.microsoft.com/apps) and create a new app.<br><br>
The first part contains basic information like name, description and company information. In this tab, an Application (client) ID is requested.<br> That corresponds to the ClientID of the bot in [Azure Portal](https://portal.azure.com/).<br><br>
The second tab corresponds to the branding of the bot, it will contains its icon and colours for UI components.


## Step 7 - Interact with the bot