The following track will go through the basics of creating a personalized web page with uCreateXM JS.
The example here uses the materials from the SDK contents, downloadable through [this link](https://github.com/XMPieLab/uCreateXMJS-SDK/zipball/master).

# 1. Setup Personalized Data 

To create a personalized web page you must, at first, have a project setup in XMPie Circle. The Project hosts the website data and personalization rules through the project plan. It also contains Image and Text assets for later serving on the website. 

The [SDK Materials](https://github.com/XMPieLab/uCreateXMJS-SDK/zipball/master) contain sample campaign data in "Sample Campaign" that you can use to implement the example.    
Use the following steps to create a new Project with the sample campaign data.

1. Login to [Circle](https://eu2.xmcircle.com/CampaignFlow/) and create a new project (File->New).
2. Save it (File->Save).
3. After the Project is saved move to the "Build" Tab and Press "Connect" button to connect to campaign data
4. A dialog opens. Click the "2G Production" option.
5. The dialog asks for uProduce Connection. Select a uProduce system and account to host the project data on. Press Next.
6. The next step provides an easy starter for a campaign. Choose "Upload the Plan File" to start a project with a plan. Browse the "Sample Campaign Logic.plan" file from the "Sample Campaign" folder.
7. The Library window will now be opened. The library window lists the new campaign materials. We will use it to add a data source, from which the recipients data will come, and some image and text assets. To add a recipients data source select "Data Source" from the window menu, and "New Data Source".
8. Browse for the "Sample Recipients.xlsx" file from the "Sample Campaign" folder, and Save. The data source is now loaded. We'll adapt it for web site usages, which will provide all recipients rows with a recipient ID, and convert the text ADORs to values that may be updated in forms. To do this press now "Adapt for Web".
9. In the opened dialog choose "next". The next step will ask you to specify the format of a recipient ID. We'll use `[[First Name]].[[Last Name]]` (copy this into the text box). Press "Finish", to finalize the data source adaptation. Back in the Library window press "Save".
10. Now we'll add some text and image assets. Those will be used as sources for Image and Text File ADORs. In the "Library" window select the "Assets" tab. The opened dialog will show the assets sources list, now Empty. Press "New" to create a new asset source.
11. Select an asset source of type "Local" and provide it with a name, say "Assets". Press Save.
12. The list will now have a single "Assets" asset source. Select it by clicking its name.
13. Press the "Upload" button to upload some assets. Browse for "uProduce Assets.zip" and press the "Save" button to upload the assets to the campaign. When done, you will see a list of image and text files now populating the asset source files list.

# 2. Download Project Data configuration file

After setting up the data for the campaign, we will now download a javascript configuration file that defines the connection object for this project. To do this:

1. Open the Library window for the project, by pressing the "Library" button in the project "Build" tab.
2. Select the "Website" tab in the "Library" window.
3. Next to "Configuration file" there's an arrow. Click on it to download the configuration file.
![Download configuration](https://raw.githubusercontent.com/XMPieLab/uCreateXMJS-SDK/master/Images/downloadConfiguration.png)
4. Save the file to your website root folder as "xmpcfg.js"

The XMPL library will use the configuration information in this file to connect the web page to the project data, for fetching and updating variable data.