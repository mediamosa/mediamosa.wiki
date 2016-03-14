## Intro in MediaMosa API

### Create a asset and upload file.

Before an application is allowed to upload a mediafile, three steps
has to be performed: create an asset, create a mediafile, and create a
uploadticket. The rest calls are:

* /asset/create [POST]
* /mediafile/create [POST]
* /mediafile/{mediafile_id}/uploadticket/create [POST]

These three restcalls can be combined in one:

/upload/ticket/create [POST]

The parameter 'user_id' is required, this will be used for registration of the owner in the
asset. The rest call will provide a ticket_id, and with this a upload
call can be made:

/mediafile/upload?upload_ticket=... [POST] and the actual file in ?file

### Adding metadata to the asset

Adding metadata to the asset is performed with the rest call:

/asset/{id}/metadata [POST]

With /asset/{asset_id} [GET] details of the asset can be obtained. In
these details the metadata is given as well as a link to the still (if
the asset has a default still). A still can be generated with the
upload call parameter ?create_still=TRUE.


### Get links/view objects

Now a link to the file can be requested:

/asset/{id}/view?mediafile_id = ...

    <item>
      <output>http://..../media/1/M/M1cXqBJCFk5PiOiMLCycpckg/1.png</output>
      <content_type>image/png</content_type>
      <ticket_id>M1cXqBJCFk5PiOiMLCycpckg</ticket_id>
    </item>

Since the mediafile has no ACL rights, the link to the mediafile is
static and is build from the mediaserver and the mediafile id. With
this knowledge other non-secured mediafile links can also be
determined. For secured files, this call must be called for every view
request.



### Search 

Basic search is performed with 

/asset [GET]

Without parameters all assets are returned. Use the 'cql' parameter to
refine the search call. See the CQL document.
