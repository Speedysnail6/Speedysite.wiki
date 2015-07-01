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

4. Here comes the fun part! For each section you'd like to make editable, cut the existing content and put `<?php ss('section_name'); ?>`. Replace `section_name` of what you would like to call that specific area of the page. [?](http://pastebin.com/eQYFPdx6)
    - If you would like to keep the content in the section, you can do these three things:
        1. You can put `<?php ss('section_name', 'default content'); ?>` and replace default content with the HTML that was in that section before you made it editable. The issue is that the code cannot have single quotes unless you escape the quotes using [this](http://speedysnail6.com/quote-escape/). Also, if somebody including yourself visits the page, you have to delete the html file in the `inf` folder for the default content to update.?

        2. You can directly edit the html file in the `inf` folder and change it to the section contents. The file name is your section name with `.html` after it. If you edit that, the section on the page will update accordingly.
        3. Change it with the Speedysite editor. Log into Speedysite and click the edit button then go to source and paste the appropriate HTML in and save it!

5. Now repeat this for other sections in your site! Make sure two places don't have the same section name unless you want the content to be the same. You can also call a section on multiple pages. For example, a header or a news sidebar.

_Next step: [Special sections](#)_