# PDXM CS2 Uploader
Publishing your packaged assets (`.cok` files) is done using the `PDXM CS2 Uploader` application.

This standalone application validates and automates the publishing commands to prevent unwanted issues.

## Disclaimer
StarQ's Paradox Mods page and qstar-inc GitHub profile is the only authorized location for downloading this application. Because this application contains proprietory code related to Paradox Mods, the source code of this application is not open source. You are however using it at your own risk.

## Accessing the application
This application is shipped directly with the latest copy of the **StarQ's Workflow Kit** mod through PDX Mods. To access the application the easiest way using Skyve, add the 92671 mod to your playset; then right click to open the mod's context menu on Skyve and select "Open file location".
After opening the folder, you'll find the application named similar to `PDXM_CS2_Uploader_vX.X.X.exe`.

## Prerequisite
The application requires the Modding Toolkit to be installed from the game.
You don't need to provide any login information, your current game login will be used as the only authentication automatically.

## Using the application to upload to PDX Mods
First, copy the application exe to a new empty folder; this will be your project folder. Make sure that folder is not inside Cities Skylines II AppData folders.

Next, run the application. You'll be prompted if you want to create the `Properties` and `content` folder. Press `Y` (case insensitive) on your keyboard and press `Enter`.
Follow the on-screen instruction on the application window and edit the `PublishConfiguration.xml` file as needed.

If you're updating an already published mod (using APC or VS), you should already have a `Properties` folder. You can exit the application and replace the files inside the `Properties` folder with your own thumbnail, screenshot images, and edit the `PublishConfiguration.xml`. The `PublishConfiguration.xml` file can be edited using any text editor, even Notepad.

Remember,
- ModID is 0 for new mod; existing mod id for existing mods.
- Tag value does not matter, and will be forced to be "Code Mod" by Paradox Mods.
- Thumbnail and Screenshots value must be like "Properties/Thumbnail.png" (file name and extension can be changed, but must be in the `Properties` folder).
- Make sure each screenshot is below 2MB and does not include any space in it's name.
- Make sure there's no indentation at the start of your LongDescription lines.
- For existing mod, you need to update the ModVersion and add a Changelog value.
- The Changelog value should only include changes you're currently pushing, do not include previous changes; you don't need to add the version number on your Changelog either.
- Each of your `.cok` file should have an accompanying `.cok.cid` file

After saving the edited `PublishConfiguration.xml` file, open the `content` folder and place your files inside. Everything in the `content` folder will be uploaded to PDX Mods.

After placing the files, relaunch the application again from the project folder which now has the `content` and `Properties` folder. You'll be prompted to double check everything again and press `Y` then `Enter` to proceed. You'll be prompted one final time after validating your `PublishConfiguration.xml`. 

After pressing `Y` then `Enter` again, your mod will start uploading and you'll see logs from Paradox Mods.

Once successful, you'll receive a mod ID for uploading a new mod. You will need to use that mod ID on your `PublishConfiguration` to update your mod later. You can find the ID on your Paradox Mod page too.

Soon after, you'll receive a mail on your connected email address from Paradox Mods confirming that your mod has been published/updated.

That's all. Next time, it'll be much easier. Enjoy!