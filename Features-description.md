The application has one screen. For picture's loading enter your request and press search. The empty request will produce toast message.

Dynamic loading will request new pictures while scrolling.

If Flickr API will respond with the error, that error will be shown as toast message.

The application has two-level image caching: the first one is a fixed-size in-memory cache with LRU-cache behind, the second one is the persistent cache that serves to improve speed for same requests. The current implementation doesn't control persistent cache size due to task time restriction. 

While the user is scrolling very fast tasks for loading images which are already invisible will be canceled.

If Activity will be recreated user request will be restored.

NOTE: due to task time limitation only critical code is covered by tests.
