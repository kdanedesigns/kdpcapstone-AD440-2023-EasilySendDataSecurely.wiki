When you build an application you take your source code and output built code to upload to the S3 bucket.
Sometimes that built code differs from the original source code
.  

If you run npm build
 on your local repo You probably will have an output folder like dist at the root of your repo.
That dist folder contains your built code and that's what you copy to an S3 bucket or some kind of production environment

There may be different names and additional files when you build the code, such as map files, which exist to enable debugging tools to show you source code even though you might be debugging built code









