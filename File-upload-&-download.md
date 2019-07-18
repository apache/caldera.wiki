## Uploads

Files can be uploaded to CALDERA by POST'ing a file to the /file/upload endpoint. Uploaded files will be put in the exfil_dir location specified in the [local.yml file](https://github.com/mitre/caldera/wiki/The-local.yml-file).

### Example
```bash
curl -F 'data=@path/to/file' http://localhost:8888/file/upload
```

## Downloads

Files can be dowloaded from CALDERA through the /file/download endpoint. This endpoint requires an HTTP header called "file" with the file name as the value. When a file is requested, CALDERA will look inside each of the payload directories listed in the local.yml file until it finds a file matching the name.

Files can also be downloaded indirectly through the [payload block of an ability](https://github.com/mitre/caldera/wiki/What-is-an-ability%3F).

> Additionally, the [54ndc47 plugin](https://github.com/mitre/caldera/wiki/Plugin:-sandcat) delivery commands utilize the file download endpoint to drop the agent on a host

### Example
```bash
curl -X POST -H "file:wifi.sh" http://localhost:8888/file/download > wifi.sh
```

***

[What is a plugin?](https://github.com/mitre/caldera/wiki/What-is-a-plugin%3F)