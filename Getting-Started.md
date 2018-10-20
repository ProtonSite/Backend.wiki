So, you're interested in trying out ProtonSite for yourself, huh? Well you've come to the right place.

## Download ProtonSite
Go to the code tab, and download the code as a ZIP. Then extract the files to somewhere you're comfortable with. For better organization, you should create a new folder for all your files. There should be a private folder for all the non-public files, as contained within the ZIP.

## Private Files
ProtonSite works with a file structure that is designed to help protect your application from being hacked, by keeping all files that the public does not need to access in a private folder.

## Installation
Outside the private folder, but on the same level, create what will essentially be your public folder. The name of this isn't important, as all servers have different setups for this.

Inside your public folder, create an `index.php` file. Within that file, put the opening PHP tag, and require the autoload file.

> &lt;?php
> 
> require_once "../private/autoload.php";

## Congratulations!
You have just installed ProtonSite! Thank you for giving it a try. Next, you should check out the other wiki pages to find out how to use the different features.