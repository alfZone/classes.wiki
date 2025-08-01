# Upload File - UploadC.php

The propose for this class is to provade a méthod for upload files using put.
This class provides a simple method for uploading files using the HTTP PUT method or HTTP POST method.

🧩 Files Required

There is two files that tou need to add to your project:
* ``` UploadForm.php ```- a page exemple that use the classe UploadC. You need to change the path to UploadC.php, and the $targetDir to point to the upload directory container.
* ``` UploadC.php ``` - is the classe to perform uploads. You need also to change the value of $targetDir to point to the upload folder. On the end of the file is an instanciteion os the class and the response to a protocol, the reson of that is to responde to the call of UploadForm.php. Its better soluction create a spare script for that.