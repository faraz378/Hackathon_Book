# Quickstart: Module 1: The Robotic Nervous System (ROS 2)

## Prerequisites

- ROS 2 Humble Hawksbill (or later LTS version) installed
- Python 3.8 or higher
- Docusaurus development environment
- Basic understanding of Linux/Unix command line

## Setup Docusaurus Project

1. Install Node.js and npm (Node Package Manager)
2. Create a new Docusaurus project:
   ```bash
   npx create-docusaurus@latest my-website classic
   ```
3. Navigate to your project directory:
   ```bash
   cd my-website
   ```

## Project Structure

After setup, your project will have the following structure:
```
my-website/
├── blog/              # Blog posts
├── docs/              # Documentation files
├── src/
│   ├── components/    # React components
│   ├── pages/         # Additional pages
│   └── css/           # Custom styles
├── static/            # Static assets
├── docusaurus.config.js # Configuration file
├── package.json       # Dependencies
└── sidebars.js        # Navigation sidebar
```

## Running the Development Server

1. Start the development server:
   ```bash
   npm run start
   ```
2. Open your browser to http://localhost:3000

## Adding Module 1 Content

1. Create the module directory:
   ```bash
   mkdir docs/modules
   mkdir docs/modules/module-1-robotic-nervous-system
   ```

2. Add the three chapter files:
   - `docs/modules/module-1-robotic-nervous-system/chapter-1-introduction-to-ros2.md`
   - `docs/modules/module-1-robotic-nervous-system/chapter-2-ros2-communication-model.md`
   - `docs/modules/module-1-robotic-nervous-system/chapter-3-robot-description-with-urdf.md`

3. Update the sidebar configuration in `sidebars.js` to include the new module.

## Creating a Simple ROS 2 Node Example

1. Create a Python package for examples:
   ```bash
   mkdir -p ros2_examples/src
   ```

2. Create a simple publisher node:
   ```python
   # publisher_member_function.py
   import rclpy
   from rclpy.node import Node
   from std_msgs.msg import String

   class MinimalPublisher(Node):
       def __init__(self):
           super().__init__('minimal_publisher')
           self.publisher_ = self.create_publisher(String, 'topic', 10)
           timer_period = 0.5  # seconds
           self.timer = self.create_timer(timer_period, self.timer_callback)
           self.i = 0

       def timer_callback(self):
           msg = String()
           msg.data = 'Hello World: %d' % self.i
           self.publisher_.publish(msg)
           self.get_logger().info('Publishing: "%s"' % msg.data)
           self.i += 1
   ```

## Building for Production

To build the static site for deployment:
```bash
npm run build
```

## Deploying to GitHub Pages

1. Configure `docusaurus.config.js` with your GitHub repository details
2. Run the deployment command:
   ```bash
   GIT_USER=<your-github-username> npm run deploy
   ```

## Testing Your Setup

Verify your ROS 2 environment is properly configured:
```bash
source /opt/ros/humble/setup.bash
ros2 topic list
```

You should see a list of active ROS 2 topics if everything is set up correctly.