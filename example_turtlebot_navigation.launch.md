turtlebot_navigation을 실행하기 위한 launch 파일
```
<launch>
  <!-- Arguments -->  //변수
  //model은 burger이므로 burger로 바꿔서 사용. burger model파일의 변수도 조립한 로봇에 맞게 변형하여 사용하면 됨
  <arg name="model" default="$(env TURTLEBOT3_MODEL)" doc="model type [burger, waffle, waffle_pi]"/>

  //default map의 위치 설정
  <arg name="map_file" default="$(find turtlebot3_navigation)/maps/map.yaml"/>
  
  //rviz를 열건지 여부를 확인하는 변수
  <arg name="open_rviz" default="true"/>

  //
  <arg name="move_forward_only" default="false"/>

  <!-- Turtlebot3 -->
  
  //model에 맞게 bringup package의 remote launch를 실행. burger로 설정하면 됨
  <include file="$(find turtlebot3_bringup)/launch/turtlebot3_remote.launch">
    <arg name="model" value="$(arg model)" />
  </include>

  <!-- Map server -->
  //map server에 대한 내용을 아래 별첨
  <node pkg="map_server" name="map_server" type="map_server" args="$(arg map_file)"/>

  <!-- AMCL -->
  //adaptive monte carlo localization을 실행하는 launch file. 지도상에서 현재 위치 추정
  <include file="$(find turtlebot3_navigation)/launch/amcl.launch"/>

  <!-- move_base -->
  //
  <include file="$(find turtlebot3_navigation)/launch/move_base.launch">
    <arg name="model" value="$(arg model)" />
    <arg name="move_forward_only" value="$(arg move_forward_only)"/>
  </include>

  <!-- rviz -->
  <group if="$(arg open_rviz)"> 
    <node pkg="rviz" type="rviz" name="rviz" required="true"
          args="-d $(find turtlebot3_navigation)/rviz/turtlebot3_navigation.rviz"/>
  </group>
</launch>
```

### map_server
map_server는 disk로부터 map을 받아와 ros service로 바꿔서 제공해주는 package다.<br>
map_server와 map_saver 노드가 존재한다. map_saver는 slam으로 그린 map을 저장해주는 노드이므로 map_server에 대해서만 기술한다. <br>
##### Publish
> map_metadata (nav_msgs/MapMetaData) <br>
> map (nav_msgs/OccupancyGrid) <br>
##### Service
> static_map (nav_msgs/GetMap) <br>
##### Param
> ~frame_id (string, default: "map"): map의 이름 설정. <br>

<http://wiki.ros.org/map_server> <br> <br> <br>

+ ### *turtlebot3_remote.launch*
[turtlebot3_remote.launch](example_turtlebot3_remote.launch) <br>

+ ### *amcl.launch*
[amcl.launch](example_amcl.launch) <br>

+ ### *move_base.launch*
[move_base.launch](example_move_base.launch) <br>

+ ### *turtlebot3_navigation.rviz*
[turtlebot3_navigation.rviz](example_turtlebot3_navigation.rviz) <br>