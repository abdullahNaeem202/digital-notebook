
## Guided Example 

Suppose we want to build an website where we want to sell items, this website will have mainly two components: `frontend` and `backend`.

`frontend`: Component of a website that is loaded on a **client machine** (what the user sees on their screen and interacts with).

`backend`: Component of a website that runs on a **web server**. Main responsibilities include data processing, validating roles...

Now suppose that Alice wants to navigate to our websites homepage. The following will take place: 

- Alice types the **URL (Uniform Resource Locator)** of our website into her browser. 

- **Client Machine Role**: Once Alice presses Enter, the client machine will send an `HttpRequest` to the webserver and communicate by letting the `backend` know that someone wants to visit our website. 

- **Webserver (`backend`) Role**: The webserver takes this request and processes it and if successful, returns a `HttpResponse` back to the client machine. 

Data exchange happens via **HTTP (Hyper Text Transfer Protocol)**

Each time Alice clicks a link to a new webpage, the client will send a new `HttpRequest` to the webserver which will return a new response via HTTP. 

## How Does the `backend` Respond to Clients?

**Server-Side Rendering**: in most cases, the `backend` will render an HTML page on the webserver  and return an HTML document to the client as the response. 

- **HTML Document Format**: The HTML file that is returned to the client as the response body is usually a template file that gets rendered with data into HTML.

- **HTTP Responses**: `200 OK`, `401 Unathorized`, `403 Forbidden`, `404 Not Found`, `500 Internal Server Error`

**Generate Only The Data**: In these cases, the `backend` doesnt render the whole HTML page on the webserver, but rather only generates the **Data** needed on the page and has the client machine generate the HTML document. 

*Example*: Return only the list of products...

- This method is faster and best-practice as the webserver can now serve many more clients as its not rendering an entire HTML page. 

## Example Frontend Tools (Client-Side)

`React`, `Angular`,`Vue` are all frontend tools (client-side tools)

## Example Backend Tools (Server-Side)

`Django`, `ASP.NET CORE`, `EXPRESS`

## Server Endpoints (API)

On the webserver, we can provide different endpoints that the client can talk to in order to obtain different forms of data. 

We can provide one endpoint to get a list of products (`/products`), we can provide another endpoint to get a list of orders (`/orders`) someone has placed.

**API (Application Programming Interface)**: All these endpoints together on the webserver provide the interface clients use to talk to the `backend`. As a result, the `backend` provides an API to the clients. 

- *Example*: buttons on a remote control represent the API we use to interact with the TV.

**How Does This Apply to Django?**: We can use Django in the `backend` to build an API for our web application. Clients can use this API to get or save data. 






