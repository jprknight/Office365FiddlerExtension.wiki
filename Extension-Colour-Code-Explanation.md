**Grey** -- Sessions not directly related to Outlook, OWA or Exchange.

**Green** -- No known failure condition detected.

**Blue** -- False positives. Typically these will be HTTP 5xx server responses which are expected with Exchange Online.

**Orange** -- Warning on some event. May or may not be a critical issue. Typically HTTP 401 authentication challenges.

**Yellow** -- Undefined session response code in the extension.

**Red**-- Critical issue to pay attention to. Typically HTTP 403 Forbidden or HTTP 5xx server errors.

**Black with red text** -- HTTP 200 OK server response with the keyword 'error', 'failed' or 'exception' found in the response body, or other critical condition found. Looking to find errors and failures lurking in HTTP 200 OK server responses.

Found a session not colourised? Open an issue here: 

https://github.com/jprknight/EXOFiddlerExtension/issues