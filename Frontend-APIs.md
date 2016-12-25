All frontend APIs can be accessed from `window.ompe`.

- `ompe.loadOMPTemplate(targetElement, templatePath, params)`

  Returns: `Promise`

  This method loads a precompiled OxygenMark Page Template into the target element, which can be either an element id (as a string) or an HTML Element object.

- `ompe.loadHTMLDocument(targetElement, documentPath)`

  Returns: `Promise`

  This method loads an HTML document into the target element, which can be either an element id (as a string) or an HTML Element object.

- `ompe.loadTextDocument(targetElement, documentPath)`

  Returns: `Promise`

  This method loads a text document (auto-escaped) into the target element, which can be either an element id (as a string) or an HTML Element object.

- `ompe.makeRequest(requestMethod, requestUrl, data)`

  Returns: `Promise`

  This method makes a request with method, url and data provided and returns the response.

- `ompe.fadeIn(targetElement, timeInMilliseconds)`

  Returns: `Promise`

  This method fades in the target element.

- `ompe.fadeOut(targetElement, timeInMilliseconds)`

  Returns: `Promise`

  This method fades out the target element.
