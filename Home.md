## How to Adapt for Use in Professional Environment

First, The code assumes a certain structure in AD. In the test environment it looks like the image below.

Secondly, anything related to cities or physical worksites (e.g. certain switch parameters and mailing address variables) are also hardcoded. For instance, this code only has three different cities to choose from, and they all match with fake addresses. All of this would need to be changed before it could be deployed live.

![This is a OU structure](https://firebasestorage.googleapis.com/v0/b/powershell-illustrations.appspot.com/o/my_active_directory.PNG?alt=media&token=f9cc5043-a525-483d-8b37-f226af9fa4ec)

Anything related to department can be handled dynamically and will not require changes in code, provided that the OU structure follows the same pattern in the example above.
