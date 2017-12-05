This template was created for CRM with limited capability to pre-process emails. CRM could do only basic token replacement with no conditional flows and the requirement was to hide fields with empty values. 

The trick was to define class selector `.xxx` that hides table row by default then let token replacement to concatenate actual value of the field with selector's name and relay on rendering engine mismatching the selection hence un-hiding the row. Most of email rendering engines have very limited CSS support and initially I was struggling with ambitious CSS3 however this simple CSS hack seem to work with mainstream thick and also some online clients I tested.

For example if value of `[field 1]` value is `something` and the html is `<tr class="xxx[field 1]">`, the token replacement will alter class name to become `xxxsomething` which will 'unhide' that row.

There is a risk that if data contains value that is defined style selector following a white character some side effects may occur however for this use case it was minimal and acceptable risk.  

Example email with missing data. 

![Outlook capture](https://github.com/MaxOfLondon/responsive-email-dynamic/blob/master/capture.jpg)