## FIND WHICH EXTENSION IS ALLOW TO BE UPLOADED
We're going to use Intruder (used for automating customised attacks).
To begin, make a wordlist with the following extensions in:

![](https://i.imgur.com/ED153Nx.png) 

Now make sure BurpSuite is configured to intercept all your browser traffic. Upload a file, once this request is captured, send it to the Intruder. Click on "Payloads" and select the "Sniper" attack type.
Click the "Positions" tab now, find the filename and "Add §" to the extension. It should look like so:
 
![](https://i.imgur.com/6dxnzq6.png)