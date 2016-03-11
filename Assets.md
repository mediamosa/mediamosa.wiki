The central object in the implementation of MediaMosa is the
asset. This can be considered a unit of content. The figure shows the
relationships between the objects (collection, still, media file and
technical metadata) and the asset.

![Asset](asset.png "Asset relations")

* Asset

An asset is the basis of content in MediaMosa. An asset mainly
consists of mediafiles and properties (metadata) that describe the
asset. Typically an asset consists of one original and several
transcodings and supporting files such as stills, documents. The asset
can also be part of 0 or more collections.  An asset is ‘owned by’ an
end-user application, and shared with all people who have the same
group_id. The end-user application has the option of registering
‘ownership’ of an asset at the level of the individual end
users. MediaMosa does not track information about ownership at the
level of the individual user.  Only the owner and the MediaMosa
administrators can manage an asset.

* Mediafile

A mediafile is a file that can be stored and downloaded through
MediaMosa. In MediaMosa, a mediafile is always part of one single
asset. An asset can contain multiple mediafiles. for example versions
of the same media clip in different file formats, bit rates or
resolutions, together with an subtitle file and some stills.

* Collection

A collection consists of a group of assets. A collection has two
properties: a title and a description.  A collection is ‘owned by’ an
end-user application. The end-user application has the option of
registering ‘ownership’ of a collection at the level of the individual
end users. MediaMosa does not track information about ownership at the
level of the individual user.

* Still

A still is a non-moving image normally in a smaller format then the
original. A still is generated on the basis of a media file and stored
separately in that media file’s asset. Several stills can be stored in
one asset, only one still is the default.

* Metadata

The asset metadata records information about an asset’s properties (such
title, language, publisher).  The metadata is used in search queries
to find assets.

Technical metadata contains information about the individual media
files (such as file format and resolution or main color). Metadata
can also be added at the level of the end-user application, which is
not managed by MediaMosa. These ‘supplements’ can be stored in the
MediaMosa database in a binary large object (blob), a field which can
contain any type of data (such as ZIP files or images).

