# Front-end applications and actors

The MediaMosa backend is invoked via front-end applications, or client applications. These applications
are used by various actors.

### Client application (App)

A client application gives an enduser access to the facilities offered by MediaMosa.
MediaMosa offers a repository for the various client applications; access to the repository is, by default,
restricted to that specific app. App’s can use MediaMosa’s services to realise specific services for their users according to their own preferences. Assets and collections created by an App are therefore always owned by
the App. If desired, the App can also register the individual end users as owners of the assets and
collections. The App is responsible for correct implementation of end-user authentication.

### Management application
MediaMosa is managed through the management application. This includes:
• Managing servers (including the data repository) that can be used by MediaMosa.
• Managing Client applications.
• Accessing MediaMosa usage statistics.
• Managing media (assets, collections, metadata, etc.).
• Managing transcoding profiles.
 
## Actors
Figure 3 shows which main functions in MediaMosa are used by the various actors. These
functions (referred to as components) are described in more detail in Chapter 4.
Figure 3

## The end user
End users can play, submit and manage media files and metadata through an end-user
application. Except for the MediaMosa administrators, end users do not communicate
directly with MediaMosa. The MediaMosa services are always accessed via an application.

## Administrator
Administrators use the MediaMosa management application.

## TECHNICAL ADMINISTRATOR

The technical administrator manages the MediaMosa platform and has access to the following
functionalities:
• Managing access rights to the front-end applications.
• Managing the static configuration of the servers.
• Managing the static configuration of the mount points for the data repository.
• Managing availability of the web services.
• Managing the interpretation of the error messages.

## FUNCTIONAL ADMINISTRATOR
A functional administrator has access to the following functionalities:
• Reporting content use.
• Reporting application use.
• Monitoring the status of web services and external systems.
• Monitoring consistency between the file system and the database.
• Managing availability of the web services.
• Managing interpretation of error messages.
• Managing access rights to Client applications.
• Managing root tables (such as media types, media formats, media extensions, transcoding
profiles, etc.).
• Managing content.
• Configuring and managing quotas for users and groups.
Each organisation has its own functional administrators. They only have authorisation to change
data for their own organisation.

## MONITOR
A monitor is an administrator who only has authorisation to view server configurations and
various reports. He is not allowed to make any changes in MediaMosa.
