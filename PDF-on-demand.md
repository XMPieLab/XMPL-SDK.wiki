**Important! Currently this feature is not fully implemented. It is recommended to review this topic in order to learn a about the feature, however it is not yet available for use.**

You can easily add to your website the ability to generate a personalized PDF on demand. For example, you have a button, that upon pressing will generate a downloadable tour guide based on the recipient selections of restaurants, attraction areas and other choices in the web site, added with the personal data that you already have about them in your DB.

You can see a sample for a web page with PDF downloads in [here](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/pdfOnDemand.html).

# Initial Setup

To add a PDF download you must first add to your Circle campaign one or more XMPie print documents, an InDesign (.indd) or XLIM  (.indx) file with XMPie ADORs planted into it. The document should match the plan of the project and define a generic template for the personalized piece. It will then become available for using in your website.

# Web page usage

In the website add the `xmppdfondemand` element to create a button that the site visitor can press on in order to generate the PDF. For example:

````html
<xmppdfondemand xmp-document-id ="1" xmp-button-title="Welcome"/>
````

The element will create a simple button with the title "Welcome". Upon pressing it will generate a personalized PDF based on the document template which id is "1". While waiting for the PDF to be generated the button will become an animated waiting signal, and when done the PDF will be automatically downloaded.

Two attributes of interest for this element:

- `xmp-document-id` - The document template ID. It will indicate a circle project document which should be used for generating the personalized PDF for the viewing recipient.
- `xmp-button-title` - The button title.

That's all. Didn't say it was going to be complicated ;)

# Customizing the download GUI

You can completely change how the GUI looks like. This requires some basic Angular knowledge, which will be provided here.

This is an example of how the `xmppdfondemand` element looks like when using a custom GUI:

````html
<xmppdfondemand xmp-document-id ="2">
    <button type="button" class="btn" 
            ng-click="generateDocument()" 
            ng-disabled="status=='in progress'">Click Me</button> 
    <span ng-show="status=='in progress'">waiting</span>
    <a ng-show="status=='completed'" href="{{downloadURL}}" 
       class="xmpDownloadResult">download</a>
    <span ng-show="status=='failed'">{{errorMessage}}</span>
</xmppdfondemand>
````

Let's first note what's the same - we still use `xmppdfondemand` element, and still `xmp-document-id` is used to indicate the document template to use.  
What's different is that now there is content in the `xmppdfondemand` element. This is almost plain HTML, only that it uses a couple of elements that the usage of `xmppdfondemand` provides to implement the PDF generation starter, as well as status indication and final prepared pdf download url.

What starts the PDF generation is a call to the function `generateDocument()` like this:
````html
<button type="button" class="btn" 
        ng-click="generateDocument()" 
        ng-disabled="status=='in progress'">Click Me</button> 
````

This is not a plain javascript method, it's an angular scope method for the `xmppdfondemand` element, which is why you must call it from `ng-click`, and not from a plain `onclick`. 
The button is also using another attribute - `ng-disabled` - which defines its disabled status based on the current generation status. It will be disabled when the status is `in progress`, which is while the PDF generation is being waited on. As this is an angular status property again, `ng-disabled` is used.

The next element is this:
````html
<span ng-show="status=='in progress'">waiting</span>
````

This `span` element appears only while the status is `in progress`, which is implemented by using the angular `ng-show` attribute. It simply states "waiting". You can choose to display something else, like a waiting sign...or nothing at all.

The PDF will be downloaded, in this case, by pressing a download link which appears when the PDF generation is complete. This is done with the following element:

````html
<a ng-show="status=='completed'" href="{{downloadURL}}" 
       class="xmpDownloadResult">download</a>
````

Note that `ng-show` here compares the `status` property to `completed`, which is the status when the PDF generation is done and is OK. The link points to `{{downloadURL}}` which is populated by a URL which links to the end result PDF.

In case of error the `xmppdfondemand` property of `errorMessage` is used, to display the error message retrieved from the server. This is probably not the best thing to show, and rather you should have a retry GUI, but just in case you want the error message - know that it's available. Here is the relevant element in the above code:

````html
<span ng-show="status=='failed'">{{errorMessage}}</span>
````

The `ng-show` attribute is used again to show this span element only when the status is `failed`, and its content is set to {{errorMessage}} which is the error message that XMPL provides.

That's, of course, only an example of what you can do. Any GUI can be created to provide the desired experience for the PDF generation and download. The following summarizes the available angular state properties and methods:

- `status` - current status of PDF generation. Can be one of `initial`, `completed`,`in progress`, `failed`. 
- `downloadURL` - In case of success (status == `completed`) will have the URL that can be used for downloading the ready document.
- `errorMessage` - In case of failure (status == `failed`) will have the XMPL error message.
- `generateDocument()` - A method to call when wanting to start the PDF generation.

You may also want to use the following properties:
- `documentID` - The document template ID. Value of `xmp-document-id` attribute.
- `buttonTitle` - Value of `xmp-button-title`. If the attribute is not used it will be empty.

**Important!** If you want to have the PDF automatically downloaded when generation is done, you can use a familiar trick of adding to your custom element a hidden `iframe` element that ng-src points to the url (src is OK as well), like this:

````html
<iframe style="display:none" width="1" height="1" 
        frameborder="0" 
        ng-src="{{downloadURL | trustAsResourceUrl}}">
</iframe>
````

Note that in that `downloadURL` is followed by a pipe and `trustAsResourceUrl`, This is to avoid Javascript exceptions that result from attempting to link to a URL which is not from the website (as the URL will be from the uCreate XM Server).