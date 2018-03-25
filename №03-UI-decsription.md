I hope navigation and save buttons are obvious. (the last one appear if you change something)

![](img/03_toolbar_new.png)

* №1 The minus button is used to delete selected rows. And is equivalent of standard ALV button

![](img/03_toolbar_old.png)

Is particularly useful if you have out-of-date fields and you should delete them manually.

![](img/03_highlight_new.png)

![](img/03_highlight_old.png)

or programmatically

![](img/03_delete_old.png)



* №2 Copy to another mandant

![](img/03_copy_tol_old.png)


* №3 Put option to a request


* №4 Delete entire options (you also have to specify a request for this action)


* №5 Where used button

The last place of the constructor call is saved in the settings. And you can go to it using the `Last call` button
But if for some reason the call has been moved to another place, unfortunately this method will not work.

![](img/03_last_call_new.png)

![](img/03_last_call_old.png)

In this case, the second method (Code scan) with deep scanning for all calls to the ZCL_AQO constructor will help you.
If there are several usage of the constructor they will be highlighted in the dialog box or in a search help.

![](img/03_usage_f4.png)


