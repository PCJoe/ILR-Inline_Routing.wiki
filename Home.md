# ILR (Inline Routing)
***

I wanted to create a client side push routing system. This allows complex routing to be pushed to the browser with initializing a network call. However, the event is tracked and managed through a method in the $ilr object (the response information is displayed as console.log's). The purpose here is for layered front end applications as well as single page app's. The $ilo object can manager different URI data segments without the need to create a completely fresh URI. eg. if you have 2 routes like this xx.php?r=/test/go/&s=/works/fine/, you can update just r= and the s value will be automatically added to URI.

Here is a [Demo](http://avamframework.com/demo/ilr/demo.html)



