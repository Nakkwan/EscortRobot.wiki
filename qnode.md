app에서 ros publish, subscribe를 담당하는 부분. <br>

+ ### *member variable*
```c
private:
  int init_argc;
  char** init_argv;
  ros::Publisher start_publisher;             //경로의 시작지점을 [escort_core](escort_core)로 publish하기 위한 코드
  ros::Publisher target_publisher;            //경로의 목적지점을 [escort_core](escort_core)로 publish하기 위한 코드
  ros::Subscriber path_sub;                   //경로를 [escort_core](escort_core)로부터 받기위한 subscriber
  ros::Subscriber mask_sub;                   //경로를 위한 map mask를 [escort_core](escort_core)로부터 받기위한 subscriber
```
<br>

+ ### *member function*
```c
public:
  QNode(int argc, char** argv );                                           //생성자
  virtual ~QNode();                                                        //소멸자
  bool init();                                                             //member variable 초기화
  void StartRun(geometry_msgs::PoseWithCovarianceStamped& msg);            //경로의 시작지점을 [escort_core](escort_core)로 publish
  void TargetRun(geometry_msgs::PoseStamped& msg);                         //경로의 목적지점을 [escort_core](escort_core)로 publish

  //PathHandler for Subscribe
  void PathHandler(const nav_msgs::Path::ConstPtr& msg);                   //[GuiApplication](GuiApplication)으로 Path Signal을 보냄
  void MaskHandler(const nav_msgs::OccupancyGrid::ConstPtr& msg);          //[GuiApplication](GuiApplication)으로 mask Signal을 보냄
  //app의 main에서는 GuiApplication이 exec되고 있다.
  //ros에서 subscribe되기 위해서는 지속적으로 loop를 돌아줘야하기 때문에 
  //GuiApplication이 동작하는 Thread와 다른 Thread에서 ros::spin()을 loop문을 돌리기 위한 함수
  void run();

Q_SIGNALS:
  void rosShutdown();
  void SendPath(const nav_msgs::Path::ConstPtr& msg);
```

+ ### *Init()*
```c
bool QNode::init() {                                        //initailize ros and subscribe
  ros::init(init_argc,init_argv,"application");
  if ( ! ros::master::check() ) {
	return false;
  }
  ros::start(); // explicitly needed since our nodehandle is going out of scope.
  // Add your ros communications here.

  ros::NodeHandle nh;

  start_publisher = nh.advertise<geometry_msgs::PoseWithCovarianceStamped>("/application/start_loc", 5);
  target_publisher = nh.advertise<geometry_msgs::PoseStamped>("/application/target_loc", 5);


  path_sub = nh.subscribe("/escort_core/map_path", 100, &QNode::PathHandler, this);
  mask_sub = nh.subscribe("/escort_core/map_mask", 100, &QNode::MaskHandler, this);
  start();

  return true;
}
```


+ ### *run()*
publisher(chatter)를 publish하기 위한 함수
```c
void QNode::run() {
  ros::Rate loop_rate(100);
  //subscribe를 위한 지속적으로 loop문을 돌면서, spin을 실행시켜줌
  while ( ros::ok() ) {

    ros::spinOnce();
    loop_rate.sleep();
  }
  std::cout << "Ros shutdown, proceeding to close the gui." << std::endl;
  Q_EMIT rosShutdown(); // used to signal the gui for a shutdown (useful to roslaunch)
}
```
