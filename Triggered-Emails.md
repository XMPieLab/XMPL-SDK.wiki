You can have the XMPie system send emails as a response to events that occur on your XMPL web page. For example, when a person submits a registration form you can trigger an email that will be sent to your site administrator, or You can send a thank you email when someone submits and refer-a-friend form, to thank them for recommending the site to their friend, or You can automatically trigger a suggestion submit email by attaching a button to an email sending behavior. Lot's of options.

To trigger emails sending on success in submitting a form, you would use a `xmp-success-triggered-email` attribute on your XMPL form element (be it `xmp-refer`,`xmp-update` or `xmp-register` forms). The same attribute can be placed onyour `ng-controller` element, to send an email on success of loading the page. Use `xmp-clicked-triggered-email` attribute on any clickable HTML element to send an email when this element is clicked.

The following explains the attributes values and setup.

# Initial Setup

To setup email sending, you must create email touchpoints on your Circle projects. The email touchpoints define email templates that will be sent when triggered. You will use their IDs in the web page to trigger sending personalized emails based on them.

# Web page setup

Depending on when you are looking to trigger an email send, you will use either one of the email attributes:
- Add `xmp-clicked-triggered-email` on an element that when clicked you would like to send an email.
- Add `xmp-success-triggered-email` on either a form element that has `xmp-update`, `xmp-refer` or `xmp-register` attributes to trigger email when the form submit is successfully finished, OR on an element with `ng-controller` of either `XMPAnonymousPage` or `XMPPersonalizedPage` in order to trigger email send on their successful load.

The value of the attribute should be either one of the following:

1. A single ID of a touchpoint, for example "E1". This will cause the email identified by this touchpoint ID to be sent.
2. A comma separated list of touchpoint IDs. This will cause the all emails with the IDs to be sent
3. The ID or IDs can be not of touchpoints, but rather of email configurations which are defined by xmp-email elements. We will discuss this later.

# Customizing the email touchpoints

In addition to just indicating the email touchpoint that you want sent, you can also define other properties of the email, using other attributes on top of `xmp-clicked-triggered-email` or `xmp-success-triggered-email`. For example, using the attribute `xmp-from` on the same node you can determine the from email address of the email.  
The following provides a full list of the attributes that you can use:

'xmpSubject',
					    	'xmpFrom',
					    	'xmpFromName',
						    'xmpReplyTo',
					    	'xmpTo',
					    	'xmpToName',
					    	'xmpCc',
					    	'xmpCcName',
					    	'xmpBcc',
					    	'xmpBccName'

All attributes can use expressions....
