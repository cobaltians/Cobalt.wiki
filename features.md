An exhaustive list of Cobalt features.

### Core features

see each feature for details and usage.

| Feature              | iOs  | Android | BlackBerry10 | Tizen | **doc state** |
| -------------------- | ---- | ------- | ------------ | ----- | ------------- |
| [JSON event system](Introduction-to-Cobalt-Events)   | full | full | full | full | Ok |
| [Log](log)      | full | full | full | full | Ok |
| [Navigation Push](navigation#push)      | full | full | full | full | Ok |
| [Navigation Pop](navigation#pop)       | full | full | full | full | Ok |
| [Navigation Modal](navigation#modal)    | full | ported | no | no | Ok |
| [Navigation Dismiss](navigation#dismiss)   | full | ported | no | no | Ok |
| [Pull-To-Refresh](PullToRefresh)      | full | full | full | no | Ok |
| [Infinite Scroll](infinite-Scroll)      | full | full  | full  | full | Ok |
| [Ajax](ajax)                 | full | full | fixed | full | Ok |
| [LocalStorage](LocalStorage)                 | - | fixed | - | - | TODO |
| [Custom alerts](alerts)         | full | full | full | full | Ok |
| [Toasts](toasts) | full | full | no | no | Ok |
| [Web Layers](webLayers)| full | full  | no | no | Ok |
| [backButton / backGesture](backEvent) | - | full  | full | full | Ok |
| [openExternalUrl](openExternalUrl) | full | full  | no | no | Ok |
| [datePicker](datePicker) | full | full  | no | no | Ok |

### Plugins features

We have also built a set of features we will release as plugins or merge into the core quite soon.

| Feature              | iOs  | Android | BlackBerry10 | Tizen |
| -------------------- | ---- | ------- | ------------ | ----- |
| playVideo        | full | full | full | full |
| getGeoloc            | full | full | full | full |
| getDeviceInfo        | no | no | partial | partial |
| photoPicker (file or library)   | full | full | no | no |
| multiple photoPicker (from library)   | full | full | no | no |
| actionPicker (alert wth only buttons)    | full | full | no | no |

### Planned features

The following features are just on the paper for now. We will implement them in the coming months: 
* Enhance Web/Native communication pipe for iOS 7 & 8,
* Enhance modal look & feel for Android,
* Add page events (onPause, onResume, onShow, onDisconnect, etc.),
* Add Android action bar / iOS navigation bar customization,
* Add cross-WebView notification plugin,
* Add photo picker plugin (from camera & gallery),
* Add slideshow plugin,
* Add video player plugin,
* Add Android "up" navigation style,
* Add side menu plugin,
* Add fullscreen image with zoom plugin,
* Add device informations plugin.