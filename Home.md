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
       app.js (the main entry point and server of the landing page (the webpack chunk files for Angular and vtk.js)
       utilities
         imageLoader.js (parses one DICOM Part 10 file)
         seriesLoader.js (uses imageLoader on a full directory of images)
         volumeGroup.js (organizes by geometric sorting to form one volume)
         math.js (utilities for the above.
       routes
         routeController.js (the endpoint processing units based on koa-router)
```

## Front-End
The front-end uses Angular for the application UI and vtk.js for most of the visualization.
The build structure for the front-end.
```
  src
    app
      components (contains exam-series-list, slice-view, triplaner-view, vr-view)
      services
        exam-series-loader ( get for exam-list, series-list)
        volume-loader ( get for a volume overview from series-list, and for individual slice images)
```

