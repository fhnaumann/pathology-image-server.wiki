This page contains detailed explanations and examples on how to send files to the server and how to access them later. The server uses HTTP request to communicate. Currently two options, **create** and **read** are implemented.

# Create

The server expects the files to be encoded in a specific way. Every WSI file requires to be put into a folder. This folder is then archived (`.tar`) and compressed (`.gz). This is also known as a tarball. This tarball is then base-64 encoded and written into the [FHIR DocumentReference](https://www.hl7.org/fhir/documentreference.html) resource.

![upload seq(6)](https://github.com/fhnaumann/pathology-image-server/assets/54776552/41f99503-8416-40ac-b928-ffce67d27edd)

# Read