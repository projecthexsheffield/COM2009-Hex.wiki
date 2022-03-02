## Week 4 ROS Services: Service Client Node

<a name="code" />

#### The Code

Copy **all** of the code below into your `move_client.py` file.  Then, review [the explainer below](#explainer) to understand how this all works.

```python
#! /usr/bin/env python3

import rospy
from com2009_msgs.srv import SetBool, {BLANK}
import sys

service_name = "/move_service"
node_name = "move_service_client"

rospy.init_node(node_name)

rospy.wait_for_service(service_name)

service = rospy.ServiceProxy(service_name, SetBool)

service_request = {BLANK}()
service_request.request_signal = True

service_response = service(service_request)
print(service_response)
```

> **FILL IN THE {BLANK}!** Consider the `import` statement for [the service *Server* that we created earlier](Week-4-Move-Server) and fill in the `{BLANK}` above based on the portion of the `SetBool` service message that a service *Client* might need to use instead. (Note: the same `{BLANK}` appears in two places in the code above - **it's the same answer both times**).

<a name="explainer" />

#### The Code Explained:

***DFTS!!*** (*Don't forget the shebang!*):
```python
#! /usr/bin/env python3
```

Again, the first step when building a Python node is to import the `rospy` library so that Python and ROS can interact. This service client will use the `SetBool` service message from the `com2009_msgs` package, so we then need to import the full definition of the `SetBool` Service Message, as well as the  portion of the message that we will need to use to actually issue a service call. Finally, we import the Python `sys` module for some error handling, which we don't need to worry about too much:

After the imports we define the service that we want to call and assign this to a variable called `service_name` (we do this for convenience, since we will use this a couple of times). We also define the node name too and assign this to the variable `node_name`:

```python
service_name = "/move_service"
node_name = "move_service_client"
```

Then, we initialise this script as a ROS node, with the name that we defined above:

```python
rospy.init_node(node_name)
```

We use the `rospy.wait_for_service()` method to wait until the service that we want to call is actually running:

```python
rospy.wait_for_service(service_name)
```

Once it *is* running, we create a connection to it and specify the service message type so that the `rospy.ServiceProxy` can process the messages appropriately:

```python
service = rospy.ServiceProxy(service_name, SetBool)
```

We then create an instance of the {BLANK} part of the service message, and assign it to a variable called `service_request`. We then populate this with the data that we need to provide to the Server in order to make the service call.

```python
service_request = {BLANK}()
service_request.request_signal = True
```

> **Remember:** *Using `rossrv info` on this service message in a terminal gives us the following:*

    $ rossrv info com2009_msgs/SetBool:

    bool request_signal
    ---
    bool response_signal
    string response_message

Finally, we use the `rospy.ServiceProxy` instance that we created earlier (which was assigned to the variable `service`) to actually send the `service_request` message to the service and obtain a response back from the Server. To finish off, we print the response to the terminal to give the user some feedback:

```python
service_response = service(service_request)
print(service_response)
```

Job done.