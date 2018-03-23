* [Installation guide](Installation-guide)

##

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
some_text     TYPE string
```
