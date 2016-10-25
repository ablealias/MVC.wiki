# MVC – Model View Controller

**MVC it is a useful way to organize code, markup and control flow logic.**

**Model** – The class that deal with data and encapsulate application business logic.

**View** – The presentation and UI components 

**Controller** – The classes that handle user interaction and manage control flow in application.

User request are coming into your MVC application are handled by **actions**, which are methods of a _Controller_ class.
All action methods returning an **ActionResult** object, the **ActionResult class** is the base class for all action results. You can decide which type of action result to return based on the task that the action method is performing. Built-in action result types are listed below,

* **ViewResult – View**: Renders a view as a Web page.
* **PartialViewResult – PartialView**: Renders a partial view, which defines a section of a view that can be rendered inside another view.
* **RedirectResult – Redirect**: Redirect to another action method by using its URL.
* **RedirectToRoute – RedirectToAction / RedirectToRoute**: Redirect to another action method.
* **ContentResult – Content**: Returns a user defined content type.
* **JsonResult – Json**: Returns a serilized json object.
* **JavaScriptResult – JavaScript**: Returns a script that can be executed on the client.
* **HttpStatusCodeResutl – None**: Returns a specific http response code and description.
* **HttpUnauthorizedResult – None**: Returns the result of an unauthorized HTTP request.
* **HttpNotFoundResult – HtttpNotFound**: Indicates the requested resource was not found.
* **FileResult – File**: Returns binary output to write to the response.
* **FileContentResult – Controller.File(Byte[],String)**: Sends the contents of a binary file to the response.
* **FilePathResult - Controller.File(String,String)**: Sends the contents of a file to the response.
* **FileStreamResult – Controller.File(Stream,String)**: Sends binary content to the response through a stream. 
* **EmptyResult – (None):** Represents a return value that is used if the action method must return a null result.
