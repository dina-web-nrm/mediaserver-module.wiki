Start up with the proxy-server:

# The form:
https://api.nrm.se/MediaServerResteasy/
* Post till 'media/load' 
* Module 'Web' -
* klassen se.nrm.bio.mediaserver.rs.MediaResourceForm)

# The licenses registered in the LIC-table:
https://api.nrm.se/MediaServerResteasy/media/admin/licenses

# The configuration  registered in the CONFIG-table:
https://api.nrm.se/MediaServerResteasy/media/admin/config/development

# Post with curl:
/dw-media_docker/testing
picapica-fly.vegadare-test.b64
{"owner":"ingimar","access":"public","licenseType":"CC BY","legend":"Flying pica pica","fileName":"pica-pica-fly.jpg","taggar": ["view:flying", "country:sweden"],"fileDataBase64":"/bilden=="}

Run 
curl -L -H "Accept: application/json" -H "Content-type: application/json" -X POST -d @picapica-fly.vegadare-test.b64 http://api.nrm.se/MediaServerResteasy/media




