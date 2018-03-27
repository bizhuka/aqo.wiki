## SE38 -> ZAQO_TEST

The preconditions for the library are:
* `A programmer designs options` in the same system (MANDT) where he or she creates the code. That’s why there are no UI to create new option. They are created by ABAP code execution itself and afterwards transported to another MANDT.
(Maybe at first it seems strange but pressing F8 button is always faster than filling the form or working with dialog wizards.)

* `All options are read and saved at once`. Reading or writing them one by one is very tedious and error prone. `Global` structures and classes are good way to describe your options, but usually `local` structures are the easiest method to define them.

So if you want the parameter, you’ll write
```abap
bukrs TYPE t001-bukrs
```

and if you need SELECT-OPTION, just define it as
```abap
allowed_bukrs TYPE RANGE OF bukrs
```

flat tables and memo texts described as usual
```abap
alt_land_text TYPE SORTED TABLE OF ts_alt_land WITH UNIQUE KEY land1,
t002_tab      TYPE STANDARD TABLE OF t002 WITH DEFAULT KEY,
" one_field      TYPE STANDARD TABLE OF char30 WITH DEFAULT KEY,  " Table_line is not structure
some_text     TYPE string
```
As you can see you can define any flat table. 

The full declaration of `ts_main_opt` structure you can see in the `lcl_main` class.

After declaring options itself you need 2 variables
```abap
      mr_opt TYPE ts_main_opt,
      " Class for data maintenance
      mo_opt TYPE REF TO zcl_aqo.
```
It is preferable to read the settings at the very beginning (constructors, initialization block or class constructors are suitable for this). In the ZAQO_TEST, the last option is used

```abap
    GET REFERENCE OF mr_opt INTO lv_ref.        " ! Ref to data
    CREATE OBJECT mo_opt
      EXPORTING
        iv_object    = '$TMP'                   " Better use package or program
        iv_subobject = 'Main options'(opt)      " Any text < 30 symbols
        ir_data      = lv_ref.                  " REF #( mr_opt ) 
```

The **object** is a kind of area for all settings (it is better to use the development package). Subobject any meaningful text for a single setting. The idea is similar to tr SLG1.
Please note that a **reference to the data** is used to pass parameter to the constructor. There are reasons for this, and not only technical ones (constructors have only importing parameters), the additional benefit is that the main `SAVE` and `READ` methods therefore do not need any obligatory input parameters at all.

The public part of ` ZCL_AQO` class
 
![](img/01_public_interface.png)

And after calling constructor we can read all options at once.
```abap
      "read options
      DATA (lt_empty_field) = mo_opt-> read ().
      CHECK lt_empty_field IS NOT INITIAL.
```
The READ method returns those structure fields that have not yet been read correctly (if new fields are added to the structure). That’s why if `READ` method returns something we have to `SAVE` changes to the database.
If the productive system you can raise exception or show a message
```abap
      " Or something like that SY-SYSID <> 'DEV'
      IF zcl_aqo_util=>is_dev_mandt( ) <> abap_true.
        MESSAGE 'Attention! No options are detected'(t01) TYPE 'S' DISPLAY LIKE 'E'.
        RETURN.
      ENDIF.
```
Or try somehow to handle this case in the development system
```abap
      " Prepare only for demonstration purpose!
      " The step is optional
      init_options(
       EXPORTING
        it_empty_field = lt_empty_field
       CHANGING
        cs_opt         = mr_opt ).
```
Initialization of data is not obligatory. You can just give initial values or edit them in the tr ZAQO_EDIT itself.
```abap
    LOOP AT it_empty_field INTO DATA(lv_field).
      CASE lv_field.
        WHEN 'ALLOWED_BUKRS'.
          APPEND INITIAL LINE TO cs_opt-allowed_bukrs ASSIGNING <ls_bukrs>.
          <ls_bukrs>-sign   = 'I'.
          <ls_bukrs>-option = 'BT'.
          <ls_bukrs>-low    = '1000'.
          <ls_bukrs>-high   = '5000'.

        WHEN 'ALT_LAND_TEXT'.
          " Alternative texts for reports
          SELECT land1 landx50 AS land_txt INTO CORRESPONDING FIELDS OF TABLE cs_opt-alt_land_text
          FROM t005t
          WHERE spras = sy-langu.
```
Initialization serves for demonstration purposes only

After initialization just call save method
```abap
      mo_opt-> save ().
```
And then a window appears

![](img/01_save.png)

Maybe it’s strange to create options in the code itself. But the dialog will appear only if change structure declarations or edit values in the tr ZAQO_EDIT
After that programmer can start to edit it
In the new

![](img/01_start_diag_new.png)

Or old UI

![](img/01_start_diag_old.png)

In dev system a user can specify technical info 
 
![](img/01_main_diag_new.png)

![](img/01_main_diag_old.png)
 
Fields from left to right:
* Parameter / Select-Option / Table / Memo
* Component name
* Field description
* Changeability in other systems
* A reference to TABLE-FIELD for tech info and search helps (I could not get rid of this field) Usually it is filled in most cases automatically. In old UI if you have several BUKRS in 1 option you have to specify unique pair of TABLE-FIELD for each one. (It is FREE SELECTION dialog restriction)

If current system is not development or if press Pencil button, you’ll see the main dialog

![](img/01_main_edit_new.png)

![](img/01_main_edit_old.png)

All changes will be reflected in the `mr_opt` reference



