Blackbriar allows its users to upload files to our *AWS S3* bucket and return its URL to the caller. This endpoint is used by the frontend to upload profile avatars and forum content (along with images). Currently, there's no established file size or amount limit but there will be in the future (the current file size limit is **1MB**).

> **TODO**: This endpoint is currently usable by anyone, authenticated or not (doesn't require a token) but it needs to be secured so that only logged-in users can upload files. This endpoint also needs to only upload a certain range of filetypes; for example PDF, XLS(X), TXT, DOC(X), PNG/JPG/JPEG/GIF/SVG.

## Endpoint (Method `POST`)

`https://api.blackbriar.site/files`

## Headers

At the moment, this endpoint does not need any header besides `Authorization` (**IMPORTANT**: From May 26 to May 31, this endpoint will not need the authorization token present in the headers).

## FormData Payload

|   Key  |        Value       |
|--------|--------------------|
| `file` | The file to upload |

The file has to be a file in your hard drive that our backend will receive as a Multi-Part File, convert it to a File type in Java and then send it to S3 using the AWS SDK; finally, a URL will be returned.

## Request/Response Example (HTML + JS)

There is a special type of HTML input tag that allows users to upload files to a web server; all you need is to add a `type` attribute with the value `file` as follows.

```html
<input id="fileUpload" type="file">
```

Now that you have an id reference to it, you can retrieve it from JavaScript and grab its first and only file. Files in JavaScript use the `File` interface (you can think of it as a data type) and you can access them from the file collection list (array-like object).

```javascript
const fileInput = document.querySelector('#fileUpload')
const fileToUpload = fileInput.files[0]
```

This example uses the *fetch API* available in all modern browsers but you can use jQuery, Angular HTTP Client, Axios or vanilla XHR requests. It all depends on your needs but be aware that the flow may be different; for example, if you use Angular or React for this task, you may want to listen to the `fileselect` event on the file input element and set your file in the state object so you can access it later on without the need of using *refs*.

The following piece of code describes how to send the request and receive it as text using the *fetch API* and the FormData interface which will send the file to the endpoint as a `MultiPart` form data with a file in it.

```javascript
const formData = new FormData()

formData.append('file', fileToUpload)

fetch('https://api.blackbriar.site/files', {
  body: formData,
  method: 'POST'
})
  .then(response => response.text())
  .then(console.log)

// Console Log:
// https://s3.amazonaws.com/blackbriarfiles/YOUR_FILE
```

You may want to have all this code starting from the part where we capture the file from the input element up to the HTTP request inside a submit or button click event (or any other triggering event). As you can see in the previous block of code, we create a new `FormData` object and append a key-value pair with `file` as its key (because that's how the backend MVC controller receives it) and the value is the `File` we extract from the input element. Then, you are free to do whatever you want with the URL.

## Request/Response Example (Postman)

First, you need to send a request to the aforementioned endpoint URL, set no headers, and set the **body type** to *form-data*. Then, you need to set the `key` to `file` and select a file from your hard drive. When you click the *Send* button, you will receive a string containing the *S3* URL. Remember that you don't need to add a `Content-Type` header because the upload doesn't work well with this header.

![Postman Example](https://s3.amazonaws.com/blackbriarfiles/img.png)