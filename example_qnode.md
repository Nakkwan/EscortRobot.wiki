기본적으로 main_window의 초기화 역할을 한다. <br>
## function
---
+ ### *init()*
기본적으로 노드 (application), publisher(chatter)를 선언한다.
```c
bool QNode::init() {
	ros::init(init_argc,init_argv,"application");      //노드명은 application
	if ( ! ros::master::check() ) {                    //master ros mode가 실행이 되었는지 확인
		return false;
	}
	ros::start(); // explicitly needed since our nodehandle is going out of scope.
	ros::NodeHandle n;
	// Add your ros communications here.
	chatter_publisher = n.advertise<std_msgs::String>("chatter", 1000);          //publisher의 토픽명은 chatter
	start();
	return true;
}
```
<br>

+ ### *init(const std::string &master_url, const std::string &host_url)*
init()과 같지만 master_url와 host_url가 다를때 사용한다.
```c
bool QNode::init(const std::string &master_url, const std::string &host_url) {
	std::map<std::string,std::string> remappings;
	remappings["__master"] = master_url;        //key == __master, value == master_url
	remappings["__hostname"] = host_url;        //key == __hostname, value == host_url
	ros::init(remappings,"application");
	if ( ! ros::master::check() ) {
		return false;
	}
	ros::start(); // explicitly needed since our nodehandle is going out of scope.
	ros::NodeHandle n;
	// Add your ros communications here.
	chatter_publisher = n.advertise<std_msgs::String>("chatter", 1000);
	start();
	return true;
}
```
+ ### *run()*
publisher(chatter)를 publish하기 위한 함수
```c
void QNode::run() {
	ros::Rate loop_rate(1);                //publisher를 1초에 한번씩만 보낸다.
	int count = 0;
	while ( ros::ok() ) {
		std_msgs::String msg;
		std::stringstream ss;
		ss << "hello world " << count;
		msg.data = ss.str();
		chatter_publisher.publish(msg);
		log(Info,std::string("I sent: ")+msg.data);        //log에 해당 msg추가
		ros::spinOnce();
		loop_rate.sleep();
		++count;
	}
	std::cout << "Ros shutdown, proceeding to close the gui." << std::endl;
        //signal이 main_window와 연결되어, main_window가 shutdown되게 된다. 
	Q_EMIT rosShutdown(); // used to signal the gui for a shutdown (useful to roslaunch)
}
```
+ ### *loggingUpdated()*
main_window의 updateLoggingView()와 연결이 되는 signal이다. <br>
ui의 log의 scroll을 제일 아래로 내리는 역할


