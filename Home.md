# Getting Started
The following tutorial will take you through the basics of creating a personalized wordpress page and post with XMPL. The tutorial uses materials which can be downloaded from this link.
# Prerequisite
As a prerequisite, you should have an XMPie Circle account and an XMPL server connected to it. The XMPie Circle account will be used to set up a campaign on your uProduce server, and the XMPL server will be used to communicate that campaign information with the website.
# 1. Set up Personalized Data
We'll begin with setting up a Circle project. The project will be tied to a uProduce server on which it will define a campaign to hold the project recipient list and project assets (variable images and preset texts).

The SDK Materials folder contains sample campaign data in the "Sample Campaign" folder that you can use as an example campaign.
Use the following steps to create a new project with the sample campaign data.

Log in to Circle and create a new project (File>New).
Save the project (File>Save).
Go to the "Build" tab and click the "Connect" button to connect to campaign data.
A dialog box opens. Click the "2G Production" option.
The next dialog box asks for a uProduce connection. Select a uProduce system and account to host the project data on, and click Next.
In the next step choose "Upload the Plan File", and then upload the plan file to start a project with a plan. In the "Sample Campaign" folder browse to the "Sample Campaign Logic.plan" file, and click OK.
We now have a campaign set up on uProduce, with a basic plan. Now let's add to it a recipient list to be used as a data source.

If you just loaded the plan, the current window should be the "Library", if it s not, open it (Build>Library).
To add a recipient data source, select "Data Source" from the window menu, and then "New Data Source". Browse and select the "Sample Recipients.xlsx" file from the "Sample Campaign" folder. The data source is now loaded.
We'll now adapt it for web site usage. This will provide all recipients rows with a recipient ID, and convert the text ADORs to values that may be updated in forms. To do so, click "Adapt for Web".
In the dialog box choose "Next". The next step will ask you to specify the format of the recipient ID. We'll use [[First Name]].[[Last Name]] (copy this into the text box). Click "Finish" to finalize the data source adaptation.
In the Library window click "Save".
Finally, we will add some images and preset texts that we can later use in the webpage. When you define assets in uProduce, you can later show a different image or text (usually, an offering) to each recipient, based on what rule you have in the plan, or what is preset in the data.

In the "Library" window select the "Assets" tab. The dialog box shows the asset sources list, which is now Empty. Click "New" to create a new asset source.
Select an asset source of type "Local" and provide it with a name, such as "Assets". Click "Save".
The list will now have a single "Assets" asset source. Select it by clicking its name.
Click the "Upload" button to upload some assets to the asset source. Browse to the "uProduce Assets.zip" file in the "Sample Campaign" folder, and click the "Save" button to upload the assets to the campaign. When you are done, you will see a list of image and text files populating the asset source files list.
You have finished creating a project and a campaign.

2. Download the Configuration File
After setting up the data for the Circle project, we need to download a configuration file. The file includes javascript code that defines an object that has the project connection information. The XMPL HTML tags infrastructure uses it to connect to the project data.

To download the file do the following:

Open the Library window for the project by clicking the "Library" button in the project's "Build" tab.
Select the "Website" tab in the "Library" window.
Click the arrow next to the "Configuration file" to download it. Download configuration
Save the file as "xmpcfg.js". You will later copy it to your website root folder.
The XMPL library will use the configuration information in this file to connect the webpage to the project data, for fetching and updating variable data.