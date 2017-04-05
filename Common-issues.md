## List of known issues

### Immediate app stopping while launching backend part from PyCharm [Windows]

While starting the backend part via PyCharm IDE (`manage.py runserver`) an issue might occur when the app will close immediately without any error message, despite the fact that executing it from the command line will result in a success.

This happens due to a bug in Windows and can be fixed as follows:

* Open Run -> Edit Configurations
* In the Run/Debug Configurations window that opens, click on the far right button on the Environment Variables to open Environment Variables editing dialogue box.
* In the name field enter: =C:
* In the value field enter: c:\"
* Click OK and then apply

After that, application should work correctly.
