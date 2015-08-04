You can easily add to your website or email the ability to generate a personalized PDF on Demand. For example, you have a link, that when clicked will generate a downloadable tour guide based on the recipient's selections of restaurants, attraction areas and other choices in the website, added with personal data that you already have about them in your database.

# Initial Setup

To add a PDF on Demand link to your webpage or email you must first add and configure a PDF on Demand touchpoint in your Circle project. 

# Including the PDF on Demand Link

In the webpage or email, add the following where P1 and P2 are the friendly IDs of the PDF on Demand touchpoints in your Circle project:

````<a xmp-href="{{xmp.r['XMPie.PDF.P1']}}">View the PDF</a>````

````<a xmp-href="{{xmp.r['XMPie.PDF.P2']}}">Get your tour guide</a>````

# Executing the PDF on Demand Link

On clicking the PDF on Demand link the PDF will be available for viewing. 