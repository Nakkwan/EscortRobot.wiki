
+ ### *Initialize*
global variable들을 초기화한다.
```c
void Initialize()
{
    mappp.convertTo(mappp, CV_8UC1, 100.0/255.0);                          //Mat 변수의 element 범위를 0 ~ 255dptj 0 ~ 100으로 변경
    width = mappp.cols;
    height = mappp.rows;

    ROS_INFO("width = %d, height = %d", width, height);

    // Initial Astar
    Mat Mask;
    config.InflateRadius = round(3 / 0.01);
    astar.InitAstar(mappp, Mask, config);

    // Publish Mask
    OccGridMask.header.stamp = ros::Time::now();
    OccGridMask.header.frame_id = "map";
//    OccGridMask.info = msg.info;
    for(int i=0;i<height;i++)
    {
        for(int j=0;j<width;j++)
        {
            OccProb = Mask.at<uchar>(height-i-1, j) * 255;
            OccGridMask.data.push_back(OccProb);
        }
    }

    // Set flag
    map_flag = true;
    startpoint_flag = false;
    targetpoint_flag = false;
}
```

+ ### *StartPointCallback(const geometry_msgs::PoseWithCovarianceStamped& msg)*
Application package의 [qnode](qnode)로부터 path의 시작 지점 topic을 받아 처리하는 함수
```c
void StartPointCallback(const geometry_msgs::PoseWithCovarianceStamped& msg)
{
    startPoint.x = msg.pose.pose.position.x;
    startPoint.y = msg.pose.pose.position.y;

    // Set flag
    startpoint_flag = true;
    if(map_flag && startpoint_flag && targetpoint_flag)
    {
        start_flag = true;
        mask_flag = true;
    }

    ROS_INFO("startPoint: %f %f %d %d", msg.pose.pose.position.x, msg.pose.pose.position.y,
             startPoint.x, startPoint.y);
}
```

+ ### *TargetPointtCallback(const geometry_msgs::PoseStamped& msg)*
Application package의 [qnode](qnode)로부터 path의 목표 지점 topic을 받아 처리하는 함수
```c
void TargetPointtCallback(const geometry_msgs::PoseStamped& msg)
{
    targetPoint.x = msg.pose.position.x;
    targetPoint.y = msg.pose.position.y;

    // Set flag
    targetpoint_flag = true;
    if(map_flag && startpoint_flag && targetpoint_flag)
    {
        start_flag = true;
        mask_flag = true;
    }

    ROS_INFO("targetPoint: %f %f %d %d", msg.pose.position.x, msg.pose.position.y,
             targetPoint.x, targetPoint.y);
}
```

+ ### *main()*
qnode에서 받은 시작지점과 목표지점을 기준으로 map에서 길을 찾고, path와 mask를 publish하는 esscort_core의 main부분
```c
int main(int argc, char** argv)
{
    //  Initial node
    ros::init(argc, argv, "escort_core");
    ros::NodeHandle nh;
    ros::NodeHandle nh_priv("~");
    ROS_INFO("Start astar node!\n");

    // Initial variables
    map_flag = false;
    startpoint_flag = false;
    targetpoint_flag = false;
    start_flag = false;

    Initialize();

    // Parameter
    nh_priv.param<bool>("Euclidean", config.Euclidean, true);
    nh_priv.param<int>("OccupyThresh", config.OccupyThresh, -1);
    nh_priv.param<double>("InflateRadius", InflateRadius, -1);
    nh_priv.param<int>("rate", rate, 10);

    // Subscribe topics
//    map_sub = nh.subscribe("map_Grid", 10, MapCallback);
    startPoint_sub = nh.subscribe("/application/start_loc", 10, StartPointCallback);
    targetPoint_sub = nh.subscribe("/application/target_loc", 10, TargetPointtCallback);

    // Advertise topics
    mask_pub = nh.advertise<nav_msgs::OccupancyGrid>("/escort_core/map_mask", 1);
    path_pub = nh.advertise<nav_msgs::Path>("/escort_core/map_path", 10);

    // Loop and wait for callback
    ros::Rate loop_rate(rate);
    while(ros::ok())
    {
        if(start_flag)
        {
            // Start planning path
            vector<Point> PathList;
            astar.PathPlanning(startPoint, targetPoint, PathList);
            if(!PathList.empty())
            {
                path.header.stamp = ros::Time::now();
                path.header.frame_id = "map";
                path.poses.clear();
                for(int i=0;i<PathList.size();i++)
                {
                    geometry_msgs::PoseStamped pose_stamped;
                    pose_stamped.header.stamp = ros::Time::now();
                    pose_stamped.header.frame_id = "map";
//                    pose_stamped.pose.position.x = dst_point.x;
//                    pose_stamped.pose.position.y = dst_point.y;
                    pose_stamped.pose.position.x = PathList[i].x;
                    pose_stamped.pose.position.y = PathList[i].y;
                    pose_stamped.pose.position.z = 0;
                    path.poses.push_back(pose_stamped);
                }
                path_pub.publish(path);
                ROS_INFO("Find a valid path successfully");
            }
            else
            {
                ROS_ERROR("Can not find a valid path");
            }

            // Set flag
            start_flag = false;
        }

        if(map_flag && mask_flag)
        {
            mask_pub.publish(OccGridMask);
            mask_flag = false;
        }

        loop_rate.sleep();
        ros::spinOnce();
    }


    return 0;
}

```