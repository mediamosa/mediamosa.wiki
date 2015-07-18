A trancode profile is a set of predefined conversion parameters to facilitate conversion. It is not necessary to give all ffmpeg parameters when trying to convert an wmv file to mp4/h264, but instead a transcode of a file with a transcode is sufficient.

The Install script pre-installs some transcode profiles visible in the back-end : admin/mediamosa/config/transcode_profile. Currently defined are:

* flash 360p
* mp4 h264 360p (mobile)
* mp4 h264 480p (mobile)
* mp4 h264 720p (mobile)
* mp4 h264 360p
* mp4 h264 480p
* mp4 h264 720p
* WebM 360p
* WebM 480p
* WebM 720p
* WebM 1080p
* Theora/Ogv 360p
* Theora/Ogv 480p
* Theora/Ogv 720p
* convert image
* high quality image
* PDF

A conversion of a file is started with the restcall:

/mediafile/$mediafile_id/transcode, method [POST]

See /admin/mediamosa/tools/restcall/mediafile-%24mediafile_id-transcode/POST

for more documentation.