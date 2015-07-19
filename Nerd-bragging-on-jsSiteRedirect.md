Here's a little nerd-bragging about how cool PagePark has become for handling site redirects. 

First the demo.

Click this link...

<a href="http://discuss.userland.com/msgReader$2551">http://discuss.userland.com/msgReader$2551</a>

It should redirect you to the correct place in the archive on static.userland.com.

How this works (the bragging part).

1. There's a sub-folder of the domains folder in PagePark called "discuss.userland.com". All requests for that domain go through that folder.

2. There's a file called config.json in that folder. Here's what's in that file:

<code>{"jsSiteRedirect": "'http://static.userland.com/userLandDiscussArchive/msg' + utils.padWithZeros (parsedUrl.pathname.split ('$') [1], 6) + '.html'"}</code>

3. When the request comes in, it notices there's a jsSiteRedirect element in the config.json, and it runs the script to determine the URL to redirect to. 

4. The little script can access all the globals of the server, and the locals to the routine handling the request (that's where parsedUrl.pathname comes from). 
