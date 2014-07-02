Toasts are an elegant way of displaying non-obstructive and non-blocking information to the user. It's available on Android for a while and we sometimes see this in iOS too.

We love this feature so we have decided to make a cobalt component of it.

On Android, we use the native component. On iOS, we use [iToast](https://www.cocoacontrols.com/controls/itoast) for the moment but we have planned to recode this soon.

## Show a toast from the Web side

### cobalt.toast(message)

**message** is the text to show in the toast. If it's a string, it is passed by to the native side. If it's an object, JSON.stringify() is applied.

There is no length limit to the string you can display. **But**, toasts are shown only a few seconds, so be concise !

Toasts are stacked and displayed one after the other on Android. on iOS, if you mass-toast, only the last toast will be shown. It's the iToast behavior. When we rewrite this, we will do this better.


## Not available on Tizen and Blackberry

On Tizen and BlackBerry10, we haven't taken the time yet to code this. You can still catch the message sent by the web and show an alert or anything.

If you decide to build it as it should be, we would be glad to add it to the core of Cobalt and will send you lots of love !

## Under the hood

This is the message to sent to native to show a toast.

    {
        type: "ui",
        control: "toast",
        data: {
            message: "myMessage"
        }
    }