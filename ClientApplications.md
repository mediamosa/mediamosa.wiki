Front-end applications and actors

3.1
Introduction
The MediaMosa back end is invoked via front-end applications (section 3.2). These applications
are used by various actors (section 3.3).

3.2
Applications
The following applications have access to MediaMosa via REST invokes, for the purpose of
carrying out various tasks.

3.2.1
End-user application (EGA)
An end-user application or EGA gives an end user access to the facilities offered by MediaMosa.
MediaMosa offers a repository for the various EGA’s; access to the repository is, by default,
restricted to that specific EGA.
EGA’s can use MediaMosa’s services to realise specific services for their users according to
their own preferences. Assets and collections created by an EGA are therefore always owned by
the EGA.
If desired, the EGA can also register the individual end users as owners of the assets and
collections. The EGA is responsible for correct implementation of end-user registration.

3.2.2
White label EGA
A white label EGA is a template that can be used to develop an EGA. A white label EGA allows
you to start using MediaMosa quickly.

3.2.3
OAI harvester(s)
A harvesting system is an application that requests metadata from MediaMosa and other data
providers. Users can perform searches based on the metadata.

3.2.4
Provider application
Content providers can offer collections and assets through provider applications (such as NIBG
Teleblik) for use by multiple EGA’s. These provider applications can only upload and manage
content, not provide it to end users. Provider applications also make it possible to carry out mass
operations that are not possible with EGA’s.

3.2.5
Management application
The MediaMosa component is managed through the management application. This includes:
• Managing servers (including the data repository) that can be used by MediaMosa.
• Managing EGA authorisations.
• Accessing MediaMosa usage statistics.
• Managing media (assets, collections, metadata, etc.).
• Managing transcoding profiles.
 
3.3
Actors
Figure 3 shows which main functions in MediaMosa are used by the various actors. These
functions (referred to as components) are described in more detail in Chapter 4.
Figure 3

3.3.1
The end user
End users can play, submit and manage media files and metadata through an end-user
application (EGA). Except for the MediaMosa administrators, end users do not communicate
directly with MediaMosa. The MediaMosa services are always accessed via an EGA.
 
3.3.2
Content provider
A content provider delivers new media files and metadata to MediaMosa on a one-time or
periodic basis. Content is delivered through a provider application.

3.3.3
OAI harvester developer
The developer of the OAI harvester develops the application that requests metadata from
MediaMosa.

3.3.4
Administrator
Administrators use the MediaMosa management application.
T ECHNICAL ADMINISTRATOR
The technical administrator manages the MediaMosa platform and has access to the following
functionalities:
• Managing access rights to the front-end applications.
• Managing the static configuration of the servers.
• Managing the static configuration of the mount points for the data repository.
• Managing availability of the web services.
• Managing the interpretation of the error messages.
F UNCTIONAL ADMINISTRATOR
A functional administrator has access to the following functionalities:
• Reporting content use.
• Reporting application use.
• Monitoring the status of web services and external systems.
• Monitoring consistency between the file system and the database.
• Managing availability of the web services.
• Managing interpretation of error messages.
• Managing access rights to EGA’s.
• Managing root tables (such as media types, media formats, media extensions, transcoding
profiles, etc.).
• Managing content.
• Configuring and managing quotas for users and groups.
Each organisation has its own functional administrators. They only have authorisation to change
data for their own organisation.

M ONITOR
A monitor is an administrator who only has authorisation to view server configurations and
various reports. He is not allowed to make any changes in MediaMosa.
3.3.5
EGA developer
The developer of an EGA does not communicate directly with MediaMosa. The EGA created
and managed by the developer does.
3.3.6
Data warehouse
The data warehouse can request information on statistics from MediaMosa.
