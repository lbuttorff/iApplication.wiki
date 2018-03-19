## Views
These are the HTML code that users see when they navigate to the application in their web browser. They use a combination of HTML and Scala code (although the latter is mostly unnecessary for our purposes).

Views are located in the `app > views` folder.

### Images, Javascripts, and CSS
These are images, scripts, and stylesheets that HTML files use to do programmatic functions and also look nice.

Image assets are located in the `public > images` folder.
Javascript assets are located in the `public > javascripts` folder.
CSS assets are located in the `public > stylesheets` folder.

## Controllers
Controllers are written in Java and manage all of the middle logic between Views and Models. Controllers contain a set of `public static` methods that are used for returning a page to the user by request.

Controllers are located in the `app > controllers` folder.

## Models
Models are entity objects, written in Java, that represent data from a database. We use the included ORM in Play to map these objects to rows in a table of their given name.

Models are located in the `app > models` folder. (It does not exist at the creation of this wiki)