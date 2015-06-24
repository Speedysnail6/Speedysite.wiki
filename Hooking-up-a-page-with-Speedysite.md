After you have Speedysite installled, you can begin hooking up a page so it can be edited with Speedysite. For this example we are assuming that `speedysite.php` is in the same directory as the other pages that will be hooked up.

**Note: The file type of the page you're hooking up has to be `.php`. You can rename `.html` or `.htm` documents to `.php` and the page will still display fine.**

1. Edit the page that you'd like to hook up and at the top before `<!DOCTYPE html>` and `<html>` put this code:

        <?php
        //Tells speedysite not to plop the header on the top, but to let us handle it
        $showheader = false;

        //Adds speedysite
        require_once("speedysite.php");
        ?>
		
    `$showheader = false` will let Speedysite know now to put code on the way top of the document, because we will later use the function to put it in the `<head>` tags.
	
    `require_once("speedysite.php");` simply hooks up speedysite with the page so we can start making editable sections.

    [Need an example?](http://pastebin.com/S95duQxS)
2. Put `<?php ss_header(); ?>` inside of the `<head>` tags. This will add the code to include the text editor we will be using to edit the site content. [?](http://pastebin.com/XhnuT9GL)

3. Now, right after the `<body>` tag it opened put `<?php editbutton(); ?>`. This will add a button that shows up when you're logged into Speedysite that will allow you to edit the page. [?](http://pastebin.com/GbDmjgxn)

4. Here comes the fun part!