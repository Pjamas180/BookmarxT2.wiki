### Previous: You must already have these features for sure because they were covered in Phases 1 & 2 -
* Validation - Server side and client side for every possible input that can occur (even in your edits and deletes)
 * Need to do more client side validation **(Dennis)**
* Login & Sessioning - This basically covers session management, functionalities for logging out, changing your password and even if you forget your password.
 * Make sure this working 100%
* Security - Hashing your passwords (ideally with a randomized 'salt') hashing, logging requests as well as flagging inappropriate ones.
 * Do we have logging for this?
* Features - This includes all the basic features mentioned in phase 1 (ensure your sort and search works properly too). These features need to be javascript independent for phase 3. That means, if javascript is off, your server does all the work and if its on, you rely on your client for fetching and rendering data.
 * We need to find out how to make the application render when there's no JS turned on **(Dennis and someone else?)**
* Export/Import on server side

### What counts as 'Minimum' in Phase 3:
* Minifying your files. This includes JS, CSS and HTML.
 * This should be solved with Bower, Grunt **(Dennis)**
* Bundling CSS & JS files before sending it across.
 * This should be solved with Bower, Grunt
* Performing some sort of compression and caching
 * Already have a basic version of this **(Dennis)**
* Reporting Errors which make sense and are intuitive (not a 500 server error that your server gives by default)
 * We have 404, 403 errors 
* Keeping track of users (analytics)
 * Need something simple for this 

### What counts as 'Good' in Phase 3:
* Compressing/Reducing the amount of images used - This can be done in multiple ways such as creating one single image sprite or using SVGs
 * **We are good on this because we don't have many images**
* Reducing bloat by CSS templates / JS libraries - If you are using a template like bootstrap, try and remove all the components you do not require or look for resources which give you the bare minimum that you require (Eg, look for a css file which only gives you the grid capability of bootstrap if thats all you are using). The same logic goes if you are using Javascript libraries like JQuery or others to perform very simple operations.
 * We can do this easily by running Bootstrap and JQuery locally and deleting code we don't use
* Removing unnecessary components - If you have a huge amount of code that's animating a small portion of your screen, you probably don't really need to do that.
 * **There should not be many unnecessary components from what I remember. We've been writing the bare minimum to get everything finished.**
* Optimizing and dealing with large amounts of data - This should be done at the client, the server logic and even attempt to improve database performance (For eg: by indexing columns in your DB that are used a lot to fetch records)
 * We can definitely index user_id columns. Primary keys should already by indexed.

### What counts as 'Great' in Phase 3:
* Service workers - This is to implement a sort of partial offline or "lagged" access
* Local data store - Basically have a local copy on the client with some sort of synchronization logic so that the server and client are consistent.