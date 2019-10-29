# 1. Writing the Behavior Node (Python)
The following instructions detail how to create a behavior for the tractor that interfaces with the tractor's state controller using rospy. First, let's create a basic behavior node (_example code adapted from ROS c++ PublisherSubscriber tutorial_ ([link](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28c%2B%2B%29))):

## 1.1 The Code
Create the scripts/BehaviorEx.py file within the `/scripts` directory and paste the following inside it:
```
#!/usr/bin/env python
/*
 * @file BehaviorEx.py
 * @brief Example behavior, publishes command received on /ex_topic
 *
 * Subscribes to /ex_topic, publishes received msgs to state controller via
 * /cmd_behavior
 * @author Connor Novak
 * @date 2019-10-29
 */
import rospy
from std_msgs.msg import String

def talker():
    pub = rospy.Publisher('chatter', String, queue_size=10)
    rospy.init_node('talker', anonymous=True)
    rate = rospy.Rate(10) # 10hz
    while not rospy.is_shutdown():
        hello_str = "hello world %s" % rospy.get_time()
        rospy.loginfo(hello_str)
        pub.publish(hello_str)
        rate.sleep()

if __name__ == '__main__':
    try:
        talker()
    except rospy.ROSInterruptException:
        pass
```
## 1.2 The Code Explained

# 2. Building your nodes

# 3. Registering your Behavior