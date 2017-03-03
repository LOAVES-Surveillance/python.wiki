You want to be able to upload video to Google Drive. The code in this repository is all set up for you to do so; everything on the Pi's side is ready, but your Google account is not yet ready.  You will need to enable the Google drive API and have some files on your PI so it knows it is a trusted source.

## Setting up the PI

Starting with a fresh installation of linux remember to run `sudo apt update` and `sudo apt upgrade` to ensure that everything is up to date.  Next you must enable the camera.  You can run `sudo raspi-config` to enable the piCamera, or you can find it in the desktop menu.

Pip is a python package manager.  The package you must download in order to connect to Google Drive is called PyDrive.  To install it use `sudo pip install PyDrive`

The Pi should be all ready.

## Enabling Google Drive API

The following information can be found here: [Quickstart](https://pythonhosted.org/PyDrive/quickstart.html)

Drive API requires OAuth2.0 for authentication. PyDrive makes your life much easier by handling complex authentication steps for you.

Go to [APIs Console](https://console.developers.google.com/iam-admin/projects) and make your own project.

Search for ‘Google Drive API’, select the entry, and click ‘Enable’.

Select ‘Credentials’ from the left menu, click ‘Create Credentials’, select ‘OAuth client ID’.

Now, the product name and consent screen need to be set -> click ‘Configure consent screen’ and follow the instructions. Once finished:

Select ‘Application type’ to be Web application.

Enter an appropriate name.

Input http://localhost:8080 for ‘Authorized JavaScript origins’.

Input http://localhost:8080/ for ‘Authorized redirect URIs’.

Click ‘Save’.

Click ‘Download JSON’ on the right side of Client ID to download client_secret_<really long ID>.json.

The downloaded file has all authentication information of your application. Rename the file to “client_secrets.json” and place it in your working directory. 

Remember that it must have this exact name for PyDrive to use it.

## Running the code

Now in the directory where your "client_secrets.json"  file is located, run `python Pi_Camera.py`  to begin taking video.  Note that the first time your Pi connects to Google Drive, it will open up a browser and request your permission.  This will only happen the first time you run the code; therefore, you can run the code from the cli and avoid the desktop altogether after the first authentication process happens.