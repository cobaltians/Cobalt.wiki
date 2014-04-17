An exhanstive list of Cobalt features.

### Core features

see each features for details and usage

| Feature              | iOs  | Android | BlackBerry10 | Tizen | **doc state** |
| -------------------- | ---- | ------- | ------------ | ----- | ------------- |
| [JSON event system](Introduction-to-Cobalt-Events)   | full | full | full | full | Partial |
| [Log](log)      | full | full | full | full | Ok |
| [Navigation Push](navigation#push)      | full | full | full | full | Partial |
| [Navigation Pop](navigation#pop)       | full | full | full | full | Partial |
| [Navigation Modal](navigation#modal)    | full | ported | no | no | Partial |
| [Navigation Dismiss](navigation#dismiss)   | full | ported | no | no | Partial |
| [Pull-To-Refresh](pulToRefresh)      | full | full | full | no | Ok |
| [Infinite Scroll](infinite-Scroll)      | full | full  | full  | full | Ok |
| [Ajax](ajax)                 | full | full | fixed | full | Ok |
| [Custom alerts](alerts)         | full | full | full | full | Ok |
| [Toasts](toasts) | full | full | no | no | Ok |
| [Web Layers](Web-layers)| full | full  | no | no | Partial |
| [backButton / backGesture](backEvent) | - | full  | full | full | TODO |
| [openExternalUrl](openExternalUrl) | full | full  | no | no | Ok |


### Plugins features

We also built a set of features we will release as plugins or merge into the core quite soon

| Feature              | iOs  | Android | BlackBerry10 | Tizen |
| -------------------- | ---- | ------- | ------------ | ----- |
| **openExternalUrl**  | full | full | full | full |
| **playVideo**        | full | full | full | full |
| getGeoloc            | no | no | full | full |
| getDeviceInfo        | no | no | partial | partial |
| photoPicker (file or library)   | full | full | no | no |
| actionPicker (alert wth only buttons)    | full | full | no | no |

### Planned features

Those features are just on the paper for now. We will implement them in the next 6 months.

* getContacts (get and filter, delete and create)
* pageEvents (onPause, onResume, onShow, onDisconnect,  ...)
* showPhoto (fullscreen)
* photoGallery (fullscreen photo slideshow)
* photoPicker (from file or take a picture)


