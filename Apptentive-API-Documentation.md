# Apptentive API Documentation

## API Key
API keys should be acquired from the Apptentive website. They should be unique to each application.

## Authentication
To authenticate requests to Apptentive, include an HTTP Authorization header with the format:

    Authorization: Basic <base64 encoded API key>

Where there are no brackets around the base64 encoded key.

## Endpoint
The base endpoint for the API is currently `http://www.apptentive.com`. All method endpoints will be given as relative to this endpoint.

## Methods

### Feedback Submission

Submitting user feedback is the core of the API. The `UUID` is primarily used to identify the user. Device data is gathered to aid the application developer in debugging user problems, and should be gathered automatically, where possible.

* Endpoint: `/feedback`
* HTTP method: `POST`
* Parameters:
    * `feedback[uuid]`: The UUID of the device submitting feedback. Required.
    * `feedback[name]`: The name of the user submitting feedback. Optional.
    * `feedback[email_address]`: The email address of the user submitting feedback. Optional.
    * `feedback[model]`: The model of the device submitting feedback.
    * `feedback[os_version]`: The OS version of the device submitting feedback.
    * `feedback[carrier]`: A string describing the wireless service carrier of the device submitting feedback. Optional.
    * `feedback[feedback]`: The feedback, as a string, being submitted. Required.
    * `feedback[feedback_type]`: One of: `bug`, `praise`, `question`, `feedback`. Required.
    * `feedback[feedback_date]`: The date the feedback was created by the device user. The format corresponds to the `strftime` format `%m/%d/%Y %I:%M%p%z`. Required.
    * `feedback[screenshot]`: A screenshot, as a file. Optional.
        * If present, the HTTP request `Content-Type` should be `multipart/form-data`.
        * If not present, the HTTP request `Content-Type` should be `application/x-www-form-urlencoded`.

### Contact Updating

We want users of apps which have Apptentive support to only need to enter their name, email, etc once across all apps for the same device. For this reason, we track the latest contact information submitted with feedback by UUID. Each app should both store the most recently used contact information, and check for updated contact information either at application startup or when presenting the feedback UI.

* Endpoint: `feedback/fetch_contact`
* HTTP Method: `GET`
* Query parameters: 
    * `uuid`: A globally unique ID for the current device. On iOS, this would be the device UDID.
* Unsuccessful return: a 404 not found error.
* Successful return:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<contact>
  <name>Andrew</name>
  <uuid>46D40D5E-C99C-5E62-BC10-BA7A800BBBBB</uuid>
  <email-address>wooster@example.com</email-address>
</contact>
```
