📂 Upload File – UploadC.php

The propose for this class is to provade a méthod for upload files using put.
This class provides a simple method for uploading files using the HTTP PUT method or HTTP POST method.

🧩 Files Required

There are two essential files you need to include in your project:

1. UploadForm.php
A sample HTML form that can demonstrate how to use the UploadC class.

Configuration Required:

Update the path to UploadC.php inside this file.

Set the $targetDir variable to point to the correct upload directory on your server.

2. UploadC.php
This file contains the UploadC class that handles the file upload logic.

Configuration Required:

Set the $targetDir variable to the desired upload directory.

At the bottom of this file, there is an example instantiation of the class and its response handling. This is designed to respond to requests made by UploadForm.php.

⚠️ For better separation of concerns, it's recommended to move the upload execution logic into a dedicated handler script (e.g., uploadHandler.php).

🚀 Getting Started
Place both UploadForm.php and UploadC.php in your project.

Update the file paths and target directories as described above.

Access UploadForm.php in your browser to test file uploads.

✅ Recommended Improvements
Separate the upload logic into its own script to make the class reusable.

Add basic validation and security checks (e.g., MIME type, file size).

Consider supporting POST method if PUT is not required or supported by the client.