# Introduction
PhiBoard basically needs two things to work: some dashboard definitions and a smart home controller.

A dashboard description is a json file that specifies all the widgets that should be displayed, how the data to display should be retrieved and what actions can get performed.

As mentioned earlier PhiBoard does not attempt to communicate directly with you devices. Therefore you need a smart home hub as intermediator. This hub needs to be extended s.t it understands the commands sent by PhiBoard and delivers the data that should be displayed on it.

# Dashboard definition
A dashboard consists of a name, an ordered set of widgets and optionally an icon. Note that PhiBoard can have multiple dashboards.
Each widget has at minimum an id, a widget type and a size definition. Depending on the type a widget usually has some more specific properties.
The central element is the widget id which needs to be known by the hub as it is used to query data or trigger an action.

Example: Lets assume that you have a temperature sensor registered on your smart home hub. To display its value on the PhiBoard you would create an appropriate widget that gets an unique id. PhiBoard will then periodically request the value on the hub using this is. The hub then knows that this id belongs to your temperature sensor and returns it's value.

# Actions
Some widgets only display data while others trigger an action, i.e a button, a slider or toggle. There are even widgets that can do both or some that even can trigger different actions such as the multibutton. There are two different types of actions:

## PhiAction
Performs an action directly on the PhiBoard, i.e launch a dashboard or a local app.

## HubAction
Sends a request to the hub where it triggers an specific action. This request always contains the widget id and in some cases even an optional parameter.

# Api
PhiBoard offers a simple api that allows you to configure the device, i.e setting up the dashboards and other settings. Important depending on the current power state of the PhiBoard you might need to activate this on the device.

# State
PhiBoard will periodically send some state informations to the hub. This includes:
 - Battery state
 - Network state
 - Temperature and Humidity
 - Memory usage
 - Time