```
<launch>
  <arg name="model" default="$(env TURTLEBOT3_MODEL)" doc="model type [burger, waffle, waffle_pi]"/>
  <arg name="multi_robot_name" default=""/>

  //turtlebot3의 model 불러오기
  <include file="$(find turtlebot3_bringup)/launch/includes/description.launch.xml">
    <arg name="model" value="$(arg model)" />
  </include>

  //센서 위치같은 로봇 상태의 정보를 tf로 publish
  <node pkg="robot_state_publisher" type="robot_state_publisher" name="robot_state_publisher">
    <param name="publish_frequency" type="double" value="50.0" />
    <param name="tf_prefix" value="$(arg multi_robot_name)"/>
  </node>
</launch>
```

+ ### *description.launch.xml*
[description.launch.xml](example_description.launch.xml)

+ ### *robot_state_publisher*
[robot_state_publisher](example_robot_state_publisher)