turtlebot3의 naigation 예제는 다음과 같이 이루어진다.
```
$ roslaunch turtlebot3_bringup turtlebot3_robot.launch   //로봇을 구동하여, turtlebot3_core와 turtlebot3_lds 노드를 실행한다.
$ roslaunch turtlebot3_navigation turtlebot3_navigation.launch    //네비게이션 실행
$ rosrun rviz rviz -d 'rospack find turtlebot3_navigation'/rviz/turtlebot3_nav.rviz   //목적지 지정과 결과 확인을 위한 rviz 실행
```

gazebo에서 가상 시뮬레이션의 경우 다음과 같이 실행된다. 
```
$ roslaunch turtlebot3_gazebo turtlebot3_world.launch               //가상 환경을 위한 gazebo 환경 불러오기
$ roslaunch turtlebot3_navigation turtlebot3_navigation.launch      //navigation 실행
$ roslaunch rviz rviz -d 'rospack find turtlebot3_navigation'/rviz/turtlebot3_nav.rviz    //목적지 설정을 위한 rviz실행
```

+ ### navigation의 topic

| topic 명 |    변수 이름     |   설명    |
| :---- | :---- | :---- |
|/odom | nav_msgs/Odometry | local path planning에 사용 |
|/tf | tf/Message | IMU를 기준으로 센서들의 위치를 기술 | 
|/scan | sensor_msgs/LaserScan | 센서로부터 측정된 거릿값. AMCL에 사용 |
|/move_base_simple/goal | geometry_msgs/PoseStamped |  목표 좌표를 지정. 예제에서는 rviz를 사용하여 지정함 |
|/map | nav_msgs/GetMap | map_server를 통해, Occpancy Grid map을 받음 |
|/cmd_vel | geometry/msgs/Twist | 움직이는 로봇의 속도를 publish |

<br>

+ ### navigation의 파일 구성

##### launch

| launch | content |
| ------ | ------ |
| turtlebot_navigation.launch | navigation을 실행 |
| amcl.launch | amcl의 각종 parameter 값을 담은 file로, navigation.launch가 실행되면서 실행 | 

##### param
param은 yaml파일로 표현이 된다.

| param | content |
| ------ | ------ |
| /param/move_base_params.yaml | motion을 총괄하는 move_base의 param을 설정하는 파일 |
| /param/costmap_common_param_burger.yaml | costmap은 이동시, free, obstacle을 판단할때 사용되는 개념 | 
| /param/global_costmap_param.yaml | 전역 경로 설정 시 사용되는 costmap | 
| /param/local_costmap_param.yaml | 국부 경로 설정 시 사용되는 costmap | 
|/param/dwa_local_planner_params.yaml | 이동에 대한 명령을 내리는 것에 대한 param을 설정 |

##### rviz
<pre> /rviz/turtlebot3_nav.rviz : rviz의 설정을 담은 파일이다. </pre>

<br>

+ ### *turtlebot_navigation.launch*
##### [turtlebot_navigation.launch](example_turtlebot_navigation.launch)
navigation이 실행되었을 때 실행되는 topic들은 다음과 같다.
![navigation_rqt](uploads/47f2edb576b6dbab6b0262efc4855baf/navigation_rqt.png)

<http://wiki.ros.org/navigation>
<br>
<http://wiki.ros.org/nav_core>
<br>
<https://github.com/ros-planning/navigation/tree/melodic-devel/global_planner/src>
<br>
<https://answers.ros.org/question/338925/path-planning-for-turtlebot3_navigation-package/>