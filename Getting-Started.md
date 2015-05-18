The following track will go through the basics of creating a personalized webpage with XMPL.
The example here uses the materials from the SDK contents, downloadable through [this link](https://github.com/XMPieLab/uCreateXMJS-SDK/zipball/master).

# Prerequisite
As a prerequisite, you should have an XMPie Circle account and an XMPL server connected to it.
The XMPie Circle account will be used to set up a campaign on your uProduce server, and the XMPL server will be used to communicate that campaign information with the website.

# 1. Set up Personalized Data 

We'll begin with setting up a Circle project. The project will be tied to a uProduce server on which it will define a campaign to hold the project recipient list and project assets (variable images and preset texts).

The [SDK Materials](https://github.com/XMPieLab/XMPL-SDK/zipball/master) folder contains sample campaign data in the "Sample Campaign" folder that you can use as an example campaign.   
Use the following steps to create a new project with the sample campaign data.

1. Log in to [Circle](https://eu2.xmcircle.com/CampaignFlow/) and create a new project (File -> New).
2. Save the project (File -> Save).
3. After the project is saved, go to the "Build" tab and click the "Connect" button to connect to campaign data.
4. A dialog opens. Click the "2G Production" option.
5. The dialog asks for a uProduce connection. Select a uProduce system and account to host the project data on, and click Next.
6. The next step provides an easy starter for a campaign. Choose "Upload the Plan File" to start a project with a plan. Browse to the "Sample Campaign Logic.plan" file from the "Sample Campaign" folder and click OK.

We now have a campaign set up on uProduce, with a basic plan. Now let's add to it a recipient list to be used as data source.

1. If you just loaded the plan, the current window should be "Library", if it s not, open it via Build -> Library.
2. To add a recipient data source, select "Data Source" from the window menu, and "New Data Source".38. Browse for the "Sample Recipients.xlsx" file from the "Sample Campaign" folder, and Save. The data source is now loaded. We'll adapt it for web site usages, which will provide all recipients rows with a recipient ID, and convert the text ADORs to values that may be updated in forms. To do this press now "Adapt for Web".
3. In the opened dialog choose "next". The next step will ask you to specify the format of a recipient ID. We'll use `[[First Name]].[[Last Name]]` (copy this into the text box). Press "Finish", to finalize the data source adaptation. Back in the Library window press "Save".

Last thing, we will add some images and preset texts that we can use later in the web page. When you define assets in uProduce, you can later show a different image or text (normally, an offering) to each recipients, based on what rule you have in the plan, or what is preset in the data.

1. In the "Library" window select the "Assets" tab. The opened dialog will show the assets sources list, now Empty. Press "New" to create a new asset source.
2. Select an asset source of type "Local" and provide it with a name, say "Assets". Press Save.
3. The list will now have a single "Assets" asset source. Select it by clicking its name.
4. Press the "Upload" button to upload some assets to the asset source. Browse for "uProduce Assets.zip" file from the "Sample Campaign" folder and press the "Save" button to upload the assets to the campaign. When done, you will see a list of image and text files now populating the asset source files list.

Done creating a Project and creating a campaign.

# 2. Download Configuration File

After setting up the data for the Circle project, we need to download a configuration file. The file includes javascript code that defines an object that has the project connection information. The XMPL HTML tags infrastructure uses it to connect to the projec data.

To download the file do this:

1. Open the Library window for the project, by pressing the "Library" button in the project "Build" tab.
2. Select the "Website" tab in the "Library" window.
3. Next to "Configuration file" there's an arrow. Click on it to download the configuration file.
![Download configuration](https://raw.githubusercontent.com/XMPieLab/XMPL-SDK/master/Images/downloadConfiguration.png)
4. Save the file to your website root folder as "xmpcfg.js"

The XMPL library will use the configuration information in this file to connect the web page to the project data, for fetching and updating variable data.

# 3. Setup a local web site folder

Now we are ready for creating our first web site.     
Create a folder on your computer, and copy the "xmpcfg.js" file from the previous step into this folder.

We will need the XMPL library code and some other relevant resources.  In the [SDK Materials](https://github.com/XMPieLab/XMPL-SDK/zipball/master) you will find a "Getting Started Site" folder. In it there is a "deps" folder. copy it to the website folder.   
"deps" folder contain jQuery and the XMPL library in "jQuery" and "xmp" folders respectively. 

# 4. Create your first web page

Create an 'index.html' file and paste into it the following code:

````html
<!doctype html>
<html lang="en" ng-app="xmp.app">
<head>
	<meta charset="utf-8">
	<title>Sample Recipient Page</title>
	<link href="./deps/xmp/css/xmp.css" rel="stylesheet" media="screen">
</head>
<body>
	<div ng-controller="XMPPersonalizedPage" xmp-cloak>
		<div>hello {{xmp.r['First Name']}} {{xmp.r['Last Name']}}</div>
		<div><img xmp-image-asset="xmp.r['MainImage']"/></div>
	</div>


  	<script src="./deps/jquery/jquery-1.10.2.min.js"></script>
  	<script src="./deps/xmp/js/xmp.min.js"></script>
	<script src="./xmpcfg.js"></script>
</body>
</html>
````

Save it, and dbl click, to load it in your default web browser. 
At first, you will see nothing. You will have to add a Recipient ID to the file URL in order to see some personalized data.    

In the address bar of the browser change "index.html" to "index.html?rid=Jane.Jones" and press enter. 
The web page should look like this now:    
![HelloWorld](https://raw.githubusercontent.com/XMPieLab/XMPL-SDK/master/Images/HelloWorld.png)

You can see other personalized pages by providing a different recipient ID. Try for example
"index.html?rid=Mike.McAndrews" or "index.html?rid=Gina.Green"

**Success!** 
We got a personalized web page.

# 5. A little bit of extra, Starting up and HTTP server
Some of the examples in this SDK show links that redirect to other personalized pages. The recipient ID is passed then through cookies. For this to work you will have to run the site not through dbl click, but rather install in on an http server (of your choice) and browse to the site URL. A simple method to achieve this is to use the `http-server` of nodeJS.
This entry will provide instructions to install it:

1. Install NodeJS - If you don't have node, go to [https://nodejs.org/](https://nodejs.org/), download the installer and install it.
2. Install http server - Open terminal/command prompt. type `npm install http-server -g`. enter. This should install the site
3. To run the sample site via http-server, use the terminal to get to the sample site folder, and type `http-server`. The site should now be available from the browser via `http://localhost:8080`. To stop the server when done playing with the sample press `ctrl-c`.


# Next
In [[Your First Personalized Page]] we will inspect the HTML file to realize how personalization is achieved.