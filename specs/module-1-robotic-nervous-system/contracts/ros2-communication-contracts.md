# API Contracts: Module 1: The Robotic Nervous System (ROS 2)

## ROS 2 Node Communication Contract

### Node Creation
- **Endpoint**: `rclpy.create_node(node_name)`
- **Request**: node_name (string)
- **Response**: Node object
- **Purpose**: Create a new ROS 2 node for communication

### Publisher Creation
- **Endpoint**: `node.create_publisher(msg_type, topic_name, qos_profile)`
- **Request**:
  - msg_type: message type definition
  - topic_name: string identifier for topic
  - qos_profile: Quality of Service settings
- **Response**: Publisher object
- **Purpose**: Create a publisher to send messages on a topic

### Subscription Creation
- **Endpoint**: `node.create_subscription(msg_type, topic_name, callback, qos_profile)`
- **Request**:
  - msg_type: message type definition
  - topic_name: string identifier for topic
  - callback: function to handle incoming messages
  - qos_profile: Quality of Service settings
- **Response**: Subscription object
- **Purpose**: Create a subscription to receive messages from a topic

### Service Client Creation
- **Endpoint**: `node.create_client(srv_type, srv_name)`
- **Request**:
  - srv_type: service type definition
  - srv_name: string identifier for service
- **Response**: Client object
- **Purpose**: Create a client to call services

### Service Server Creation
- **Endpoint**: `node.create_service(srv_type, srv_name, callback)`
- **Request**:
  - srv_type: service type definition
  - srv_name: string identifier for service
  - callback: function to handle service requests
- **Response**: Service object
- **Purpose**: Create a server to provide services