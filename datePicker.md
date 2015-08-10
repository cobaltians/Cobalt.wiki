
datePicker is the ability to use **`<input type="date" ... />`**in your web pages and have a native date picker.

On iOS, this feature works well without any change but the placeholder text of the input is never shown. On Android, the input appears as a basic text input before kitkat, and we have already experienced crashs on kitkat.

We have fixed this all.

<div style="text-align:center">
	<div style="margin: 10px auto">
		<img style="width: 100px; margin: 0 35px" src="pictures/datepicker-android.png">
		<img style="width: 100px; margin: 0 35px" src="pictures/datepicker-ios.png">
	</div>
</div>

## How to use this in your HTML pages ?

Simply add an input type=date in your web page. Cobalt will automatically grab them and enhance them.

## Options

There are some datePicker options. Add them in the cobalt.init call :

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
            clear : "Clear"
        },


**format** : (Android) On iOS, the date value is formatted by the device language. On Android, you may want to have a pretty input value as well. Default value is formatted this way : `yyyy-mm-dd`

With the format option, you can change the display format of the input. format function receives a string representing the date value with format `yyyy-mm-dd`. Return an other string to have a localized string on Android too.

Example : 

    cobalt.init({
        debug:true,
        datePicker:{
            format:function(value){
                //from yyyy-mm-dd to dd/mm/yyyy
                var values=value.split('-');
                return (values.length==3) ? values.reverse().join('/') : value;
            }
        }
    });

**placeholderStyles** : (iOS) a string containing placeholder default styles.

default is `"width:100%; color:#AAA;"`. You may want to adjust color or line-height according to your input styles.



## Retrieving the value

If you didn't change the format function, you can use the value as usual with myInput.value or your favorite framework $(myInput).val() function.

If you change the format function, **the value of the input will not match the real value anymore**.

You can use a function to get the real value like this : 

    cobalt.datePicker.val(myInput)

This value returns the standard `yyyy-mm-dd` formatted string value.

See working example in catalog app.


## dynamic content

If your web form is added after the HTML page loaded, the date input won't be found at Cobalt startup. So you will have to init the datePicker by hand, after you inserted it into the body.

To enhance a date input after page load, use :

    cobalt.datePicker.init();

