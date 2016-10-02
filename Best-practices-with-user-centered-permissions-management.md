We can apply best practices with user-centered permissions management by leveraging and extending such as consent receipt as depicted below
______

Note: (The key.jwks file can be generated at https://mkjwk.org/ - it's just a plain rsa key, copy the results of the "keypair" box into a file. N)

1.) Go to https://github.com/OpenConsent/ConsentReceipt and Download Zip to get a copy of CRClient foder 


<img width="1089" alt="screen shot 2015-12-09 at 12 35 58 am" src="https://cloud.githubusercontent.com/assets/8837791/11678780/e6cfe5ca-9e18-11e5-9114-e35d6a4ecd66.png">


2.) Open ClientToCT.html with a text editor and make changes to the title of web client form (optional step)


<img width="1080" alt="screen shot 2015-12-09 at 1 07 09 am" src="https://cloud.githubusercontent.com/assets/8837791/11678787/f52092d2-9e18-11e5-8cc8-814dbc87c8ee.png">

3.) Go to orgsetup/CRClient/, open js folder, then open main.js with text editor of your choice

<img width="739" alt="screen shot 2015-12-09 at 1 12 42 am" src="https://cloud.githubusercontent.com/assets/8837791/11678796/07166642-9e19-11e5-9fed-58b78eeee020.png">

4.) At the top of main.js file change the HOST point to the Consent Server API service location provided (this is subject to change)

In the client app demo is edited to point to the currently running service on Heroku:

For the example we used this: HOST = "https://boiling-caverns-7193.herokuapp.com/api";

The formal "reference implementation" of ConsentReceipt host API code (as linked in the [main.js file](https://github.com/OpenConsent/ConsentReceipt/blob/gh-pages/CRClient/js/main.js)) can be found at: 
 https://still-caverns-2170.herokuapp.com/

**UPDATE LINE 3 [OF THE main.js FILE](https://github.com/OpenConsent/ConsentReceipt/blob/gh-pages/CRClient/js/main.js) WITH THE URL TO YOUR OWN HEROKU INSTANCE OF THE API OR FOR TESTING USE THE REFERENCE IMPLEMENTATION AT:  https://still-caverns-2170.herokuapp.com**

<img width="586" alt="screen shot 2015-12-09 at 1 18 07 am" src="https://cloud.githubusercontent.com/assets/8837791/11678806/208c5a14-9e19-11e5-8d3a-471141ca91df.png">

5.) Upload the entire folder CRClient to the home or root directory of your web server maintained by a hosting company such as GoDaddy. If your website is wwww.MYWEBSITE.com , you’ll be able to view the consent receipt request form at www.MYWEBSITE.com/CRClient/ClientToCR.html,  if CRClient folder is uploaded at the root of your website. 

As an example, this demo Client app has been uploded onto Storewell.us website’s GitHub repo (example 3rd party client) and is linked to the domain name via GoDaddy. 


6.) In the example demo, browse to
Storewell.us/CRClient/ClientToCR.html

<img width="1058" alt="screen shot 2015-12-09 at 12 26 28 am" src="https://cloud.githubusercontent.com/assets/8837791/11678928/492e73d4-9e1a-11e5-80bc-f29ec4dd89ba.png">


7.) In order to send a consent and get the receipt back, fill in the form and click the ‘Create Receipt’ button at the bottom. 

On the right hand side of the form, the returned receipt content will be displayed. Click ‘Download Receipt’ to receive a file with a unique alphanumeric string as your receipt. 

<<img width="556" alt="screen shot 2015-12-09 at 12 27 36 am" src="https://cloud.githubusercontent.com/assets/8837791/11678813/2bc32d04-9e19-11e5-8205-c007945d657c.png">
