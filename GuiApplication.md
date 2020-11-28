app의 main_ui 처리를 담당하는 부분<br>
[qnode](qnode)로부터 ros로 subscribe된 topic을 받는다.<br>

+ ### *member variable*
```c
private:
    ShopType shops[20];                                       //List of shop
    QNode qnode;                                              //for ros pub, sub
    geometry_msgs::PoseWithCovarianceStamped startpoint;      //start point of path (current location)
    geometry_msgs::PoseStamped targetPoint;                   //target point of path (destination shop)
    nav_msgs::OccupancyGrid occMap;
    cv::Mat map;                                              //map을 저장하기 위한 opencv의 Mat변수
```

+ ### *member function()*
```c
public:
    GuiApplication(int argc, char **argv, QWidget *parent = nullptr);   //생성자
    void Init();                                                        //member variable 초기화
    bool eventFilter(QObject *watched, QEvent* event);                  //Qlabel 등 event 발생시 처리를 위한 함수 
    cv::Mat loadFromQrc(QString qrc, int flag = cv::IMREAD_COLOR);      //opencv에서 qt의 resource를 불러와 쓰기 위한 함수
    Ui::GuiApplication *ui;

private slots:
    void on_SearchButton_clicked();                                     //search 버튼 클릭 event 처리
    void on_Catesearch_clicked();                                       //category tab의 search 버튼 클릭 event 처리
    void on_PathButton_clicked();                                       //path 버튼 클릭 event 처리
    void on_Showinfo_clicked();                                         //showinfo 버튼 클릭 event 처리
    void GetPath(const nav_msgs::Path::ConstPtr& msg);                  //qnode로 부터 signal을 받은 후 처리를 위한 slot

```

+ ### *GuiApplication()*
생성자. member 변수 초기화를 위한 Init()함수를 호출하고, qnode와의 signal, slot연결, ros로 topic 전달에 사용될 변수 등록, qnode 초기화 등을 진행한다. 
```c 
GuiApplication::GuiApplication(int argc, char **argv, QWidget *parent)
  : QDialog(parent), ui(new Ui::GuiApplication), qnode(argc, argv)
{
  ui->setupUi(this);
  Init();

  //ros topic 전송을 위한 변수 등록
  qRegisterMetaType<nav_msgs::Path::ConstPtr>("nav_msgs::Path::ConstPtr");

  //qnode와 signal slot 연결
  QObject::connect(&qnode, SIGNAL(rosShutdown()), this, SLOT(close()));
  QObject::connect(&qnode, SIGNAL(SendPath(const nav_msgs::Path::ConstPtr&)), this, SLOT(GetPath(const nav_msgs::Path::ConstPtr&)));


  //initailize Location
  startpoint.pose.pose.position.x = 200.0;
  startpoint.pose.pose.position.y = 150.0;

  targetPoint.pose.position.x = 0.0;
  targetPoint.pose.position.y = 0.0;

  qnode.init();
}
```

+ ### *Init()*
member variable을 초기화하는 함수<br>
shop의 정보를 초기화하고, ui를 설정한다.

```c
void GuiApplication::Init() {
    string name[10]={"0","Mcdonalds", "Starbucks","TGIfriday", "Dior", "Nike", "Twosome Place", "Chanel", "Adidas", "Toilet" };
    string pname[10]={"0", "mcdonalds.jpg", "starbucks.jpg", "friday.jpeg", "dior.jpeg", "nike.jpg", "twosome.jpg", "chanel.jpg", "adidas.jpeg", "toilet.jpeg"};
    int category[10]={-1, 1, 2, 1, 4, 3, 2, 4, 3, 5};

    //shop들의 위치 초기화
    cv::Point loc[10] = {cv::Point(0, 0), cv::Point(95, 150), cv::Point(90, 200), cv::Point(205, 205), cv::Point(317, 208),
                        cv::Point(320, 139), cv::Point(295, 205), cv::Point(321, 74), cv::Point(212, 72), cv::Point(95, 70)};

    for(int i=1; i<=9; i++){
        shops[i].SetRecord(i, category[i], name[i], pname[i]);
        shops[i].SetLocation(loc[i]);
    }

    //ui에서 map 설정
    const int w = ui->maplabel->width();
    const int h = ui->maplabel->height();
    ui->maplabel->setPixmap(QPixmap(":/maps/map.pgm").scaled(w,h,Qt::IgnoreAspectRatio));

    //add event of label
    ui->currentLoc_label->installEventFilter(this);
    ui->reload_label->installEventFilter(this);

    //opencv Mat 변수에 resource의 사진 설정
    map = loadFromQrc(":/maps/map.pgm", CV_LOAD_IMAGE_COLOR);
}
```
+ ### *GetPath(const nav_msgs::Path::ConstPtr& msg)*
qnode로 부터 받은 path(qnode는 astar package로 부터 경로를 받음)를 ui에 그려주기 위한 코드
```c
void application::GuiApplication::GetPath(const nav_msgs::Path::ConstPtr& msg){
  //Mat변수에 map을 clone함. 현재 위치는 지속적으로 표시되는 것이 좋다고 생각되어, 현재 위치는 map변수에 바로 적용이 되지만 path는 따로 clone을 해줌
  cv::Mat pathmap = map.clone();

  //Mat변수의 정보 확인
  int mapheight = pathmap.rows;
  int mapwidth = pathmap.cols;
  int mapch = pathmap.channels();       //channel은 색상(3 channel), gray(1channel)의 여부를 확인하기 위함

  ROS_INFO("get map from connect width: %d, height: %d, channel: %d", mapwidth, mapheight, mapch);

  cv::Point point;

  //map에 path를 그리는 작업
  for(vector<geometry_msgs::PoseStamped>::const_iterator it = msg->poses.begin(); it != msg->poses.end();  ++it){
    //iterator로 포인트 값을 받아오고
    point.x = it->pose.position.x;
    point.y = it->pose.position.y;

    //라인을 그려줌
    //라인의 끝점을 같게하여, point를 그리도록 함.
    //scalar 부분은 RGB 색상임
    //맨 마지막 변수는 라인의 두께를 의미
    cv::line(pathmap, point, point, cv::Scalar(255, 0, 0), 2);
  }

  ROS_INFO("Draw Successful");

  //OpenCV의 Mat변수를 QPixmap으로 변경하여, ui에 넣기 위한 코드
  ui->maplabel->setPixmap(QPixmap::fromImage(QImage((unsigned char*) pathmap.data, pathmap.cols, pathmap.rows, QImage::Format_RGB888)));
}
```

+ ### *loadFromQrc(QString qrc, int flag)*
OpenCV의 imread로는 qt의 resource에 있는 사진을 불러올 수 없기 때문에 resource의 사진을 Mat 변수에 저장하기 위한 함수
```c
cv::Mat application::GuiApplication::loadFromQrc(QString qrc, int flag)
{
    //double tic = double(getTickCount());

    QFile file(qrc);
    cv::Mat m;
    if(file.open(QIODevice::ReadOnly))
    {
        qint64 sz = file.size();
        std::vector<uchar> buf(sz);
        file.read((char*)buf.data(), sz);
        m = cv::imdecode(buf, flag);
    }
    return m;
}
```

+ ### *eventFilter(QObject *watched, QEvent *event)*
Qlabel로 설정한 현재 위치와 reload 버튼은 클릭 trigger가 존재하지 않는다. <br>
따라서 따로 click에 대한 eventfilter를 설정하여 처리해준다.
```c
bool application::GuiApplication::eventFilter(QObject *watched, QEvent *event){
  //만약 reload버튼이 클릭이 되었다면
  if(watched == ui->reload_label && event->type() == QMouseEvent::MouseButtonPress){
      //map을 resource에서 새로 받아와 저장  
      map = loadFromQrc(":/maps/map.pgm", CV_LOAD_IMAGE_COLOR);
      const int w = ui->maplabel->width();
      const int h = ui->maplabel->height();
      ui->maplabel->setPixmap(QPixmap(":/maps/map.pgm").scaled(w,h,Qt::IgnoreAspectRatio));
      ROS_INFO("Reload Map");
  }else if(watched == ui->currentLoc_label && event->type() == QMouseEvent::MouseButtonPress){  //현재 위치 버튼이 클릭 되었다면 resource에서 새로 받아와서

      cv::Mat currentmap = loadFromQrc(":/maps/map.pgm", CV_LOAD_IMAGE_COLOR);
      cv::Point point;

      //현재 위치에 해당하는 변수
      point.x = startpoint.pose.pose.position.x;
      point.y = startpoint.pose.pose.position.y;

      ROS_INFO("Currnt Position x: %d, y: %d", point.x, point.y);

      //line으로 표시해줌
      cv::line(currentmap, point, point, cv::Scalar(0, 100, 255), 5);

      ui->maplabel->setPixmap(QPixmap::fromImage(QImage((unsigned char*) currentmap.data, currentmap.cols, currentmap.rows, QImage::Format_RGB888)));

      //path를 그리더라도 현재 위치는 소멸되지 않기 위해, map에 저장
      map = currentmap;
  }

  return QDialog::eventFilter(watched, event);
}
```
+ ### *on_SearchButton_clicked()*
search 버튼 클릭 event 처리
```c
void application::GuiApplication::on_SearchButton_clicked() {
    QString sname = ui->NameEdit->text();
    
    //아무것도 입력이 되지 않았을 때 처리
    if(sname.isEmpty()){
      ROS_WARN("Text is empty");
      return ;
    }
    for(int i=1; i<=9; i++) {
        if(shops[i].GetName()==sname.toStdString()) {
            ui->shopnamelab->setText(sname);
            int catenum = shops[i].GetCategory();
            if(catenum==1) ui->Catelab->setText("Restaurant");
            else if(catenum==2) ui->Catelab->setText("Caffe");
            else if(catenum==3) ui->Catelab->setText("Clothes");
            else if(catenum==4) ui->Catelab->setText("Accesories");
            else if(catenum==5) ui->Catelab->setText("toilet");

            QString photopath, shoppath;
            photopath=":/shops/";
            shoppath=QString::fromStdString(shops[i].GetPhoto());
            photopath=photopath+shoppath;
            const int w = ui->Imagelabel->width();
            const int h = ui->Imagelabel->height();

            //매장의 위치를 targetPoint로 저장함
            targetPoint.pose.position.x = shops[i].GetLocation().x;
            targetPoint.pose.position.y = shops[i].GetLocation().y;

            ui->Imagelabel->setPixmap(QPixmap(photopath).scaled(w,h,Qt::IgnoreAspectRatio));

            break;
        }
    }

}
```

+ ### *on_Catesearch_clicked()*
category tab의 search 버튼 클릭 event 처리
```c
void application::GuiApplication::on_Catesearch_clicked()
{
    ui->Shoptable->clearContents();
    QString cate = ui->comboBox->currentText();
    int icate;
    if(cate=="Restaurant") icate = 1;
    else if(cate=="Caffe") icate = 2;
    else if(cate=="Clothes") icate = 3;
    else if(cate=="Accesories") icate = 4;
    else icate = 5;

    int counts = 0;
    for(int i=1; i<=9; i++) {
        if(shops[i].GetCategory()==icate) {
            counts++;
            QString sname = QString::fromStdString(shops[i].GetName());
            QString snum = QString::number(shops[i].GetId());
            ui->Shoptable->setRowCount(counts);

            QTableWidgetItem* qsnum = new QTableWidgetItem(snum);
            QTableWidgetItem* qsname = new QTableWidgetItem(sname);
            qsnum->setTextAlignment(Qt::AlignCenter);
            qsname->setTextAlignment(Qt::AlignCenter);

            ui->Shoptable->setItem(counts-1, 0, qsnum);
            ui->Shoptable->setItem(counts-1, 1, qsname);
        }
    }
}
```

+ ### *on_PathButton_clicked()*
path 버튼 클릭 event 처리
```c
void application::GuiApplication::on_PathButton_clicked()
{
    /*find the location of the selected shop and make a map with the path */
    /* replace the map*/
    startpoint.header.stamp = ros::Time::now();
    startpoint.header.frame_id = "startPoint";

    targetPoint.header.stamp = ros::Time::now();
    targetPoint.header.frame_id = "targetPoint";

    //qnode의 publish 코드를 실행
    qnode.StartRun(startpoint);
    qnode.TargetRun(targetPoint);

    //publish한 코드를 release하기 위한 spin()
    //spinonce가 아닌 spin을 쓰게 되면 지속적으로 빈 buffer를 돌리기 때문에 app이 오류 걸린다.
    ros::spinOnce();
}
```

+ ### *on_Showinfo_clicked()*
showinfo 버튼 클릭 event 처리
```c
void application::GuiApplication::on_Showinfo_clicked()
{
    int index = ui->Shoptable->currentRow();
    if(index == -1){
      ROS_WARN("Item is not selected");
      return ;
    }
    QTableWidgetItem *qsnum = ui->Shoptable->item(index, 0);
    QString snum = qsnum->text();
    int id = snum.toInt();
    for(int i=1; i<=9; i++) {
        if(shops[i].GetId()==id) {
            ui->tabWidget->setCurrentIndex(0);
            ui->shopnamelab->setText(QString::fromStdString(shops[i].GetName()));
            int catenum = shops[i].GetCategory();
            if(catenum==1) ui->Catelab->setText("Restaurant");
            else if(catenum==2) ui->Catelab->setText("Caffe");
            else if(catenum==3) ui->Catelab->setText("Clothes");
            else if(catenum==4) ui->Catelab->setText("Accesories");
            else if(catenum==5) ui->Catelab->setText("toilet");

            targetPoint.pose.position.x = shops[i].GetLocation().x;
            targetPoint.pose.position.y = shops[i].GetLocation().y;

            QString photopath, shoppath;
            photopath=":/shops/";
            shoppath=QString::fromStdString(shops[i].GetPhoto());
            photopath=photopath+shoppath;
            const int w = ui->Imagelabel->width();
            const int h = ui->Imagelabel->height();
            ui->Imagelabel->setPixmap(QPixmap(photopath).scaled(w,h,Qt::IgnoreAspectRatio));

            break;
        }
    }
}
```