[Overview](#overview) | [Authentication](#authentication) | [Scopes](#scopes) | [Errors](#errors) | [Records](#records)

# <a name="overview"></a> Overview

The Apptentive API is located at https://api.apptentive.com.  All requests must be made over https/SSL.

All API responses are returned as JSON.

# <a name="authentication"></a> Authentication

All Apptentive APIs require OAuth2 authentication.  For authentication as an App (e.g. to post a record), the access token is generated in advance and available on the Apptentive website.

You may authenticate through the use of an Authorization header as follows:

    Authorization: OAuth e57807eb99f8c29f60a27a75a80fec6e

or by setting the `oauth_token` query parameter in your request to your access token:

    curl -i https://api.apptentive.com/...?oauth_token=e57807eb99f8c29f60a27a75a80fec6e

# <a name="records"></a> Records

[Creation](#record_creation) | [Retrieval](#record_retrieval) | [Archive and Activation](#record_archive) | [Messages](#message_creation)

## <a name="record_retrieval"></a>Retrieval

You can retrieve a listing of all records for a given app via [GET] `/apps/:id/records` (replace :id with the id of the app):

    curl -i https://api.apptentive.com/apps/:id/records?oauth_token=...

You can retrieve a specific record submitted by an app via [GET] `/records/:id` (replace :id with the id of the record to retrieve):

    curl -i https://api.apptentive.com/records/:id?oauth_token=...

You can retrieve the most recent user fields (from a record that has some user data present) for a given device uuid via [GET] `/records/recent_user` and setting the `uuid` parameter.  This is useful if you want to pre-populate user contact information across multiple apps on a given device.  If the provided uuid is not in the SHA1 format, only records with the given uuid scoped to the authenticated app will be returned; otherwise records from all apps will be searched.

    curl -i https://api.apptentive.com/records/recent_user?uuid=...&oauth_token=...

## <a name="record_creation"></a>Creation

You can create a record via [POST] `/records`:

    curl -i https://api.apptentive.com/records?oauth_token=...

The following input parameters are supported; none of the parameters are required and all formats are supported unless otherwise noted:

* `record[data][:key]`

    May be used to send arbitrary app specific data to be stored as hash with a key of `:key` and the provided value.  Nested values may be created by nesting keys: `record[data][:key1][:key2]`.  Example:  `curl -F "record[data][user][token]=..." -F "record[data][user][join_date]=..." -F "oauth_token=..." https://api.apptentive.com/records` will create a data hash of `{user: {token: ..., join_date: ...}}`

* `record[file][:key]`

    May be used to send files associated with the record and associated with the given `:key`.  Multiple files may be sent by using different keys.  You may send the content-type along with the file; otherwise it will attempt to be determined from the file extension and/or binary header.  Known file types (e.g. images) will be available for display on the website.  Example:  `curl -F "record[file][screenshot]=@screenshot.gif;type=image/gif" -F "record[file][crash_log]=@crash.txt;type=text/plain" F "oauth_token=..." -i https://api.apptentive.com/records`

* `record[date]`

    The date and time that the record was recorded on the client.  This may be different than the date and time that the record was actually uploaded to the server.  If sent in `%m/%d/%Y %I:%M%p%z` format, this value will be available to filters and queries on the site.  If not sent in this format the date will be saved as a string.

* `record[tags]`

    May be used to submit tags for the record as a comma separated list.  Example: `curl -F "record[tags]=iOS,crash,..." -F "oauth_token=..." -i https://api.apptentive.com/records`

* Feedback Structure
    * `record[feedback][feedback]`

        May be used to submit user provided feedback as a string.  Will be treated as text\plain.

    * `record[feedback][type]`

        May be used to categorize the type of user provided feedback as a string.  (Example: "bug", "suggestion", etc.).  

* User Structure
    * `record[user][name]`

        May be used to store the name of the user associated with this record.

    * `record[user][email]`

        May be used to store the email address of the user associated with this record.  No validation is performed on the submitted email to ensure that it is a valid email address.

    * `record[user][phone_number]`

        May be used to store the phone number of the user associated with this record.  The phone number will be stored as a string without any validation on the format of the phone number.

    * `record[user][street]`

        May be used to store the street address of the user associated with this record.

    * `record[user][city]`

        May be used to store the city of the user associated with this record.

    * `record[user][state]`

        May be used to store the state of the user associated with this record.

    * `record[user][zip_code]`

        May be used to store the zip_code of the user associated with this record.

    * `record[user][country]`

        May be used to store the country of the user associated with this record.

    * `record[user][birthday]`

        May be used to store the birthday of the user associated with this record.  If sent in `%m/%d/%Y` format, this value will be available to filters and queries on the site.  If not sent in this format the birthday will be saved as a string.

* Device Structure
    * `record[device][os_name]`

        May be used to store the OS name of the device associated with this record. (e.g. iOS, Mac OS).

    * `record[device][os_version]`

        May be used to store the OS version of the device associated with this record.  Stored as a string.

    * `record[device][manufacturer]`

        May be used to store the manufacturer of the device associated with this record.

    * `record[device][model]`

        May be used to store the model of the device associated with this record.

    * `record[device][uuid]`

        May be used to store the unique identifier of the device associated with this record.

    * `record[device][carrier]`

        May be used to store the carrier of the device associated with this record.  (e.g. Sprint, China Mobile)

* Client Structure
    * `record[client][version]`

        May be used to store the version number of the Apptentive client associated with this record.

    * `record[client][author]`

        May be used to store the author of the Apptentive client associated with this record.

    * `record[client][language]`

        May be used to store the programming language of the Apptentive client associated with this record.

Data sent outside of these fields and structures are ignored.

## <a name="record_archive"></a> Archive / Un-Archive

Archived records are excluded from the developer inbox, but still available on the system to queries and searches.  You can toggle the archive state of a record via: [PUT] `/records/:id/toggle_archive` (replace :id with the id of the record to toggle):

    curl -i -X PUT https://api.apptentive.com/records/:id/toggle_archive?oauth_token=...

## <a name="message_creation"></a> Message Creation

You may add a message to a record via: [POST] `/records/:id/messages` (replace :id with the id of the record to add a message to).  The following fields are supported (required files are noted and marked with an asterisk):

* `message[body]`*

    The body of the message to add.  Required

* `message[subject]`*

    The subject of the message to add.  Required.

* `message[sender_email]`*

    The email address of the message creator.

* `message[sender_name]`*

    The name of the message creator.

As an example:


    curl -i -X POST https://api.apptentive.com/records/:id/messages?oauth_token=...?subject=Message_Subject&body=Message_Body&sender_name=Chester
