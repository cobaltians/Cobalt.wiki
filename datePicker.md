datePicker is the ability to use **<input type="date" ... />** in your web pages and have a native date picker.

On iOs this feature works well without any changes but the placeholder text of the input is never shown. On Android the input appears as a basic text input before kitkat, and we experienced crashs on kitkat.

We fixed this all.

## How to use in your HTML page ?

Simply add an input type=date in your web page. Cobalt will automatically grab them and enhance them.

## Options

There is some datePicker options. Add them in the cobalt.init call :

    cobalt.init({
        debug:true,
        datePicker:{
            ...
        }
    });

Here are the options available :

**enabled** : default is true. enable Cobalt datePicker enhancement.

**texts** : (Android) Object representing texts labels to use for Android picker. Here is the default object :

        texts:{
            validate : "Ok",
            cancel : "Cancel",
            delete : "Clear"
        },

**format** : (Android) On iOs the date value is formatted by the device language. On Android you may want to have a pretty input value as well. Default value is formated this way : `yyyy-mm-dd`

With the format option, you can change the display format of the input. format function receive a string representing the date value with format `yyyy-mm-dd`. Return an other string to have a localized string on Android too.

Example : 

    cobalt.init({
        debug:true,
        datePicker:{
            format:function(value){
                //from yyyy-mm-dd to dd/mm/yyyy
                var values=value.split('-');
                if (values.length==3){
                    return [values[2],values[1],values[0]].join('/')
                }
                return value
            }
        }
    });

**placeholderStyles** : (iOS) a string containing placeholder default styles.

default is `"width:100%; color:#AAA;"`. You may want to adjust color or line-height according to your input styles.



## Retrieving the value

If you didn't changed the format function, you can use the value as usual with myInput.value or your favorite framework $(myInput).val() function.

If you changed the format function the value of the input does not match the real value anymore.

You can use a function to get the real value like this : 

    cobalt.datePicker.val(myInput)

This value is a JSON object like this one : 

    {
        day : 14,
        month : 4,
        year : 2016
    }

See working example in catalog app.