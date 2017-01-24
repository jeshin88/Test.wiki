To make the directory work, we need to set up a symbolic link inside the Test directory (for the tables and graphs subdirectories) as follows:

In PC via CommandPrompt (Example: Choose Handelsbanken\Articles Folder)

1. Open Command prompt as an administrator

    1.1. Click Start, click All Programs, and then click Accessories.

    1.2. Right-click Command prompt, and then click Run as administrator.


2. Type into the window
mklink /D "C:\Users\jeshin\Documents\GitHub\Test\Articles" "C:\Users\jeshin\Dropbox\Handelsbanken\Articles"
