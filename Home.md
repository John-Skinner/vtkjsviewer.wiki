# Overview of Design
## Server 
The server pushes up DICOM information.
The database for the DICOM image is a directory tree of DICOM files.
The directory structure is 
```
root
   exams ...
     series ...
       images ...
```

The server is built using Koa (koa/router, koa-bodyparser, dicom-parser, and gl-matrix.
The server build structure is as follows.
```
 server
   src
     app
       app.js (the main entry point)
       utilities
         imageLoader.js (parses one DICOM Part 10 file)
         seriesLoader.js (uses imageLoader on a full directory of images)
         volumeGroup.js (organizes by geometric sorting to form one volume)
         math.js (utilities for the above.
       routes
         routeController.js (the endpoint processing units based on koa-router)
```


