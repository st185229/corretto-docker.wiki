Welcome to the corretto-docker wiki!
 the GitHub portal for your repository, click the Wiki tab.

Select the page that you created earlier.

Select Edit.

In the text area of the page, enter the following text:

text

Copy
Testing Webhook
Select Save Page to save your update.

Select the Settings tab.

Click Webhooks in the navigation panel on the left.

 Note

The webhook will indicate that the message was not processed correctly; it will generate an HTTP 400 error. The webhook is providing a payload that your function app wasn't expecting, and doesn't include a name parameter. You will learn how to parse the payload for a Gollum event in the next unit.