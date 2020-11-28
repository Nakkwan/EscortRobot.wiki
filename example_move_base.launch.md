모션 계획에 대한 launch 파일이다. <br>
각 param에 대한 yaml파일에는 
planning의 주기, publish 주기, free, obstacle 범위 지정, 로봇의 외형의 치수 등이 있다. <br>
```
<launch>
  <!-- Arguments -->
  <arg name="model" default="$(env TURTLEBOT3_MODEL)" doc="model type [burger, waffle, waffle_pi]"/>
  <arg name="cmd_vel_topic" default="/cmd_vel" />              //로봇의 속도에 관한 topic 명 설정
  <arg name="odom_topic" default="odom" />                     //odometrt에 관한 topic 명 설정
  <arg name="move_forward_only" default="false"/>

  <!-- move_base -->
  <node pkg="move_base" type="move_base" respawn="false" name="move_base" output="screen">
    <param name="base_local_planner" value="dwa_local_planner/DWAPlannerROS" />

    //로봇의 치수, 그에 대한 공간 설정
    <rosparam file="$(find turtlebot3_navigation)/param/costmap_common_params_$(arg model).yaml" command="load" ns="global_costmap" />
    <rosparam file="$(find turtlebot3_navigation)/param/costmap_common_params_$(arg model).yaml" command="load" ns="local_costmap" />

    //planning, publish 주기 설정
    <rosparam file="$(find turtlebot3_navigation)/param/local_costmap_params.yaml" command="load" />
    <rosparam file="$(find turtlebot3_navigation)/param/global_costmap_params.yaml" command="load" />

    //동작(노드 정지 여부, 속도 control 주기, global planning 주기)을 설정
    <rosparam file="$(find turtlebot3_navigation)/param/move_base_params.yaml" command="load" />
    
    //최종적 이동 속도를 robot에 넘기는 부분에 대한 param (최대 속도, 직진에 대한 flag가 바뀌기 전에 이동해야하는 거리 등)
    <rosparam file="$(find turtlebot3_navigation)/param/dwa_local_planner_params_$(arg model).yaml" command="load" />
    <remap from="cmd_vel" to="$(arg cmd_vel_topic)"/>
    <remap from="odom" to="$(arg odom_topic)"/>
    <param name="DWAPlannerROS/min_vel_x" value="0.0" if="$(arg move_forward_only)" />
  </node>
</launch>
```