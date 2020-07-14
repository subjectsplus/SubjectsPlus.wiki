(See the changelog for additional details:  https://github.com/subjectsplus/SubjectsPlus/blob/master/CHANGELOG.md )

### New Default Theme: SPLux

The new default theme (splux) comes in 3 color scheme variants, each associated to a CSS file. To get started:

1. Update to the latest version of the master branch on GitHub.  Make sure your local copy has the following folders and files:
 
/themes/splux/ 

includes/header_splux.php,  

includes/footer_splux.php 

assets/css/public/sp-lux-default.css [blue] 

assets/css/public/sp-lux-greens.css  

assets/css/public/sp-lux-reds.css 

subjects/guide.php

2. Go to SP Control and navigate to Admin > Edit Config > Basic Settings > Appearance and put "splux" into the Use a Theme and Header Switcher area.  Hit save.

![theme switcher](https://github.com/agdarby/agdarby.github.io/blob/master/wiki-images/300px-Theme-switcher.png)

In this case, you could switch between the default theme and the splux one on a per guide basis.  

If you just wanted to use the splux option, you would remove default (and the comma).  

3. The final step is to go into any existing guides and set the new theme to "splux".
 
4. When you view the home page, database list, etc., you will see the blue splux theme.

5. You can update your logo and menu navigation options by editing the following file: includes/header_splux.php

6. The new CSS files are uncompressed allowing you to make edits or create your own color scheme variant.


## Disabled CKEditor plugins

CKEditor plugins are now disabled by default. This means that the following buttons will not work on the Default Box pluslet when you update to the latest version of SubjectsPlus:

![ckeditor plugins](https://github.com/agdarby/agdarby.github.io/blob/master/wiki-images/300px-Ckeditor-plugins.png)

To enable them again go to these files and remove the die("Disabled!"); line at the top:

ckeditor/plugins/subsplus_asset/php/getExistingRadioButtons.php

ckeditor/plugins/subsplus_faq/php/getFaqCheckboxes.php

ckeditor/plugins/subsplus_resource/php/getResourceRadioListSearch.php

ckeditor/plugins/subsplus_sub_spe/php/getStaffCheckboxes.php

ckeditor/plugins/subsplus_toc/php/getLinkCheckboxes.php

You should also uncomment lines 29 and 48 on the file ckeditor\config.js:

Line 29:  // { name: 'subjectsplus', groups: [ 'subsplus_resource', 'subsplus_asset' , 'subsplus_faq', 'subsplus_cat_link' ] },

Line 48: // ['subsplus_resource', 'subsplus_asset' , 'subsplus_faq' , 'subsplus_cat_link', 'Abbr']


## Guides not being added to collections

Github Issue number 1416

The collection_subject table doesn't have a default value for the sort column.

If you already have SubjectsPlus installed, please run the following SQL query in your database:

USE `Your-SubjectsPlus-Database-Name`;

ALTER TABLE collection_subject;

ALTER sort SET DEFAULT 0;


## Layout Updates

To change a section layout the section must be selected first.
 
### What you see if you have not selected a section 

![layout box](https://github.com/agdarby/agdarby.github.io/blob/master/wiki-images/300px-Layout-box.png)

### Select a Section 

To activate the Layout flyout choices click the arrows button on the appropriate section

![Select a section](https://github.com/agdarby/agdarby.github.io/blob/master/wiki-images/300px-Activate-layout.png)


### Choose a Layout 

Choose layout

![choose layout](https://github.com/agdarby/agdarby.github.io/blob/master/wiki-images/300px-Choose-layout.png)

## Chat Pluslet

A LibraryH3lp pluslet has been added. 

To enable it go to Admin > Config Site > API

### Chat Config Settings

![chat config form](https://github.com/agdarby/agdarby.github.io/blob/master/wiki-images/300px-Chat-config-form.png)

### Chat Pluslet View 

![chat](https://github.com/agdarby/agdarby.github.io/blob/master/wiki-images/300px-Chat.png)
