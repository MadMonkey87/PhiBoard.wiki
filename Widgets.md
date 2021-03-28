# Icon
A simple widget with a title and an icon that can trigger an apiAction or a phiAction when pressed

# Text
A simple widget with a title, a large text in the middle and optionally a small description at the top. The title and the description gets updated periodically trough the api. Can trigger an apiAction or a phiAction when pressed. If no action is defined the content will be updated from the api

# IconToggle
This widget is similar to the icon toggle but it consists of multiple icons. Pressing the widget will switch to the next icon (and it's title). Note that this widget cannot launch a phiAction

# WebIcon
Similar to the icon widget but the icon gets loaded dynamically from the web. The icon gets updated periodically. Note that the image currently must have a fixed size
	
# DoubleSwitch
Similar to the icon widget but contains two icons. Note that this widget cannot launch a phiAction but can define two apiActions

# MultiSwitch
Displays a list of buttons where each button has a title and a small icon. The amount of available buttons depends on the widget size. This widget can trigger a phiAction or an apiAction per button

# Progress
Displays a value graphically and as text with a title. The visual appereance and the automtic update can be configured. Note that the widget might look slightly different depending on its size. Can trigger an apiAction or a phiAction when pressed. If no action is defined the content will be updated from the api

# Slider

# Spinner
Displays a title, a formatted float value and two buttons increase or decrease the value. The formatting of the value as well as minimum, maximum and step size can be configured. The buttons do not trigger an action but the updated value will be pushed to the api. The upper part of the widget can trigger an apiAction or a phiAction when pressed

# Multimedia
Displays the current song or movie and provides some controls. The widget changes its appereance depending on the size
	
# Graph
Displays a graph where its data is fetched trough the api. The widget gets updated periodically. Depending on the size of the widget 3 buttons are displayed that can be used to change the query params. Can trigger an apiAction or a phiAction when pressed. If no action is defined the content will be updated from the api

# Time
Displays the current date and time. Can trigger an apiAction or a phiAction when pressed. 

# PhiInfo
Displays some PhiBoard internals such as memory usage and more.