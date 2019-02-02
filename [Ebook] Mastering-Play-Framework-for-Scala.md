1. Play is fully RESTful! Representational State Transfer (REST) is an architectural style, which relies on a _stateless_, _client-server_, and _cache-enabled_ communication protocol.

2. **Stateless** means that the client state data is not stored on the server and every request should include all the data required for the server to process it successfully. The server does not rely on previous data to process the current request.


3. Play endorses the **Model-View-Controller (MVC)** pattern. According to the MVC pattern, the components of an application can be divided into three categories:
  - _Model_: This represents application data or activity
  - _View_: This is the part of the application which is visible to the end user
  - _Controller_: This is responsible for processing input from the end user

4. When a user adds a product to the cart, the transaction is handled by a controller. The view is unaware of the model and the model is unaware of the view. The controller sends commands to the model and view.
    - ![](https://www.safaribooksonline.com/library/view/mastering-play-framework/9781783983803/graphics/3803OS_01_07.jpg)

5. `resolvers` is the list of URLs from where the dependencies can be picked up and `scalacOptions` is the list of parameters passed to the Scala compiler.

6. All requests that will be supported by the application must be defined in the `conf/routes` file. Each route definition has three parts. The first part is the request method. It can be any one of _GET_, _POST_, _PUT_, and _DELETE_. The second part is the path and the third is the method, which returns a response. When a request is defined in the conf/routes file, the method to which it is mapped in the conf/routes file is called.
    - For example, an entry in the routes file would be:
    - `GET         /   controllers.SampleAppController.index`

```scala
package controllers

import play.api.mvc._
import play.api.templates.Html

object SampleAppController extends Controller {
def index = Action {
  val content = Html("<div>This is the content for the sample app<div>")
      Ok(views.html.main("Home")(content))
    }
}
```
![](https://www.safaribooksonline.com/library/view/mastering-play-framework/9781783983803/graphics/3803OS_01_08.jpg)

7. The `public` directory is essentially used to serve resources, such as stylesheets, JavaScript, and images that are independent of Play. To make these files accessible, the path to public is also added in routes by default:
    - `GET         /assets/*file            controllers.Assets.at(path="/public", file)`

8. Flow:
  - build model class IN `app/model`
  - build corresponding controller class IN `app/controller`
  - build html page IN `app/view`
  - hook up connection from RESTful call to controller IN `conf/route`

9. An `Action` in Play defines how a server should respond to a request.

10. Actions with parameters:

```scala
def fetchArtistByName(name:String) = Action {
    Ok(views.html.home(Artist.fetchByName(name)))
}
```
`GET    /api/artist/:name       controllers.Application.fetchArtistByName(name: String)
`

11. Now, take the use case of a search query. We want the action to accept query parameters, such as name and country. The action is defined as:
```scala
def search(name: String, country: String) = Action {
    val result = Artist.fetchByNameOrCountry(name, country)
    if(result.isEmpty){
      NoContent
       }
    else {
      Ok(views.html.home(result))
    }
  }
```
`GET    /api/search/artist    controllers.Application.search(name:String?="",country:String?="")`
12. `http://localhost:9000/api/search/artist?name=Franz` And  `http://localhost:9000/api/search/artist?name=Franz&country=Austri` is working for the previous change
