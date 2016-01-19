Welcome to the _android-patterns_.

_android-patterns_ is a library that helps do the most common tasks in Android in a much simpler way.

Typically, while writing Android code, a lot of time is spent writing boiler plate code. It would be helpful if all this boiler plate is packaged in a small-sized compact library that can be included in every Android project.

While there are hundreds of libraries which encapsulate boiler plate code, most of them are probably bloated. They are single-file libraries which encapsulate all the functionality when the programmer is looking for only one or two. android-patterns takes a different approach. It splits up functionality into different packages, which eventually compile to different jar files, so that the programmer can pick one or two which s/he needs for his/her specific project.

This is similar to Google's approach with their Play Services library. Initially Google released a single huge Google Play Services library providing every single functionality that they had to offer. Later they started splitting up by service, such as play-map, play-google-plus and so on. android-patterns uses the same approach.

Currently android-patterns supports the following packages of functionality:

1. Workflow: Workflow is a single flow of work to be done. This involves accessing local storage, opening activities, and whatever needs to be done under a particular flow of work. A workflow can be started by an application, an activity or by another workflow. After a flow completes its functionality, it notifies the status to a listener. Workflows can be synchronous or asynchronous.

2. Network: This contains all the functionality needed to communicate over HTTP protocol. It supports GET, POST, PUT and DELETE. To POST data, one can use URL encoded data to post text content or multipart data to upload files. There are listener callbacks to notify success, failure, network status, download progress and timeouts. The Network package depends on the Workflow package and internally uses workflow model to do network requests in the background.