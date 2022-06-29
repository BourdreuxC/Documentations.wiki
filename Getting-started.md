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

To use a bot in your project, you will need to create 2 main resources on Azure, a QnA maker and a Azure Bot.

### Qna Maker

This resource will allow to create and manage a knowledge base. Once the resource is created, you will see an hyperlink in the 2nd part of the getting started of the overview with text "QnA Maker Portal".

Click on the hyperlink and you will be redirected to [a page allowing you to create a knowledge base](https://www.qnamaker.ai/Create).

In this portal, there will be multiple steps that will allow you to create a knowledge base. If you created a QnA Maker resource in the Azure Portal, you can skip the first step. In the second one, you can search for an existing resource by selecting a tenant and a subscription. The next step is mandatory, just name your knowledge base. The fourth one allows you to populate your knowledge base with some files, that can be useful when you already have a lot of data to add (if not, you can skip this step and manually add some data later). When steps are completed, you can create the knowledge base.

Once its created, you will arrive on a page allowing to edit it. In this one, there must be a cookie bar on the top of the page if it is the first time you use it. Manage them before the following steps because some features of the page are hidden by this bar.

You can now create QnA pairs in your knowledge base that will add default elements allowing you to train your QnA. When those values are entered, you can click on the "Publish" button in the navigation bar and click on the button with the same text. That will trains the QnA and publish it on the QnA Maker Service that you linked to your knowledge base. 

When the service is published, a HTTP request is printed on the interface, get the key written in this line of the postman request (you will need to use it in the next step) :
`POST /knowledgebases/<key>/generateAnswer`.

You will be able to return on the QnA portal by using the same hyperlink from the Azure resource as before.

To link your QnA maker to the API, you must add the following elements in your Azure KeyVault :
- QnaMaker_AuthoringKey
- QnaMaker_AuthoringUrl
- QnaMaker_KnowledgeBaseKey
- QnaMaker_AppServiceUrl

You can get the **AuthoringKey** and **AuthoringUrl** from the "Keys and Endpoint" tab of the Azure QnA Maker.


The **KnowledgeBaseKey** is the one that you got from the Postman request generated when you published the Qna Maker Service.


The **AppServiceUrl** can be retrived from the App Service that has been generated with the QnA Maker is your Azure Resource Group.

The API require those values to work with the QnA Maker, so if there are missing some of them, it will not work correctly.

### Azure Bot

The Azure Bot resource is the bot that will be used in this project.

To create it, fill the mandatory values of the creation form, choose the plan that corresponds to your needs and choose "Single Tenant" type of app. To avoid errors with app registration, select the "Create new Microsoft App ID" option in creation type.

Once the resource is created, you will need to configure it on some points :
- **Channels :** Select channels that you want to add from the available channels. For example, you can add "Microsoft Teams" channel and select "Microsoft Teams Commercial (most common)" and apply.
- **Configuration :** Here you will have some information about your bot, you have to enter a "Messaging Endpoint" that corresponds to the bot project endpoint. If it is on a development environment with ngrok or from a test or production environment app service, you can enter its URL and add "/api/messaging" after it.

When the bot is configured, you will need to add some information in your Azure KeyVault :
- Bot_AppType
- Bot_AppId
- Bot_AppPassword
- Bot_AppTenantId

Values of **AppType**, **AppId** and **AppTenantId** can be found in Azure Bot "Configuration" tab.
For the **AppPassword**, you can generate it in the generated App Registration "Certificates & secrets" tab in client secrets.

## Step 6 - Add the bot to Teams

To add a bot on Teams, you will need a manifest. You can find an example [here](https://github.com/BourdreuxC/Documentations/blob/main/manifest.json).

It will contains basic information like name, company, description, icons, but also tabs and bots configuration. A list of permissions of the bot can also be found. This list will be displayed on the bot on Teams so do not forget one.

In bot configuration, enter the bot "Microsoft App ID" that you can find in the Azure Bot resource in "Configuration" tab.

The images have to be stored at the same level as the manifest.json file in a folder. Once the manifest is created and all files are present in a folder, create a ZIP archive that will contain all those files.

When the archive is done, go on the [Teams administration panel](https://admin.teams.microsoft.com/policies/manage-apps) and upload a new app. If you search for it after the upload, you will have access to a lot of information that were defined in the manifest. If there are delegated permissions, it will be asked to manage rights of the app registration of the bot.

Once all those steps are done, go on your Teams organization, into the "Applications" tab and you will find the bot. The last step is to add it to the desired teams and you will be able to interact with it.

## Step 7 - Interact with the bot

To interact with the bot, there will be some conditions. Firstly, check if it is well added to your team by trying to ping it with @BotName. If it works, you will be able to question him about any subject. 

To do this, you will need to ping the bot and precise a tag in your message (e.g. "Hey @BotName, how to make dependency injection in #csharp ?").

If he has an answer to this question with this tag, he will return it. If it does not have the answer, he will try to ping a qualified speaker with the same tag. If it does not find any response, it will return a default message.