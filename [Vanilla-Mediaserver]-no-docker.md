# Testing:

## Binary from UI

## Posting base64 using cURL


directory: docs/demo-data

**request**
```
BASE_URL="http://localhost:8080/MediaServerResteasy/media"
echo "Base URL is " $BASE_URL

curl -H "Accept: application/json" -H "Content-type: application/json" -X POST -d @corvuxcorax.b64 $BASE_URL | json_pp
```


**response**
```
{
   "mimetype" : "image/jpeg",
   "exif" : "N/A",
   "mediaURL" : "https://api.nrm.se/MediaServerResteasy/media/b55cea9b-5d90-4d61-9f7f-89c0c9965e61?format=image/jpeg",
   "isExported" : false,
   "alt" : null,
   "owner" : "ingimar",
   "hash" : "6aa628330c5c347e01786c7ff8b75e6e",
   "description" : [
      {
         "legend" : "this is corvux corax",
         "lang" : "sv_SE",
         "comment" : ""
      }
   ],
   "uuid" : "b55cea9b-5d90-4d61-9f7f-89c0c9965e61",
   "filename" : "corvux-corax.jpg",
   "visibility" : "public",
   "taggar" : "author:Ken Thomas&wikipedia:true",
   "tag" : [
      {
         "tagKey" : "author",
         "tagValue" : "Ken Thomas"
      },
      {
         "tagKey" : "wikipedia",
         "tagValue" : "true"
      }
   ],
   "lico" : [
      {
         "abbrev" : "CC BY",
         "issuer" : "http://creativecommons.org/licenses/by/",
         "name" : "Creative Commons",
         "version" : "3.0",
         "uri" : "Attribution"
      }
   ]
}
```

The log from the wildfly-server : class se.nrm.bio.mediaserver.rs.MediaResourceForm

```
01:08:19,332 INFO  [se.nrm.bio.mediaserver.rs.NewMediaResourceForm] (default task-6) in POST -> /media using multiform (base64)
```

##  Method 'public Response createMedia(FileUploadJSON form)'

```
 @POST
 @Path("")
 @Consumes(MediaType.APPLICATION_JSON)
 @Produces(MediaType.APPLICATION_JSON)
 public Response createMedia(FileUploadJSON form) {
        logger.info("in POST -> /media using multiform (base64)");
```
