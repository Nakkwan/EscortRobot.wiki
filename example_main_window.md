ui에 설정된 값에 따라 qnode를 호출하여 node 설정을 하는 코드<br>

+ ### *ReadSettings()*
WriteSettings()에서 저장한 이전 최상위 widget의 설정을 불러오는 함수
```c 
void MainWindow::ReadSettings() {
    QSettings settings("Qt-Ros Package", "application");            //불러올 setting설정
    restoreGeometry(settings.value("geometry").toByteArray());      //이전 최상위 widget의 geometry 불러오기
    restoreState(settings.value("windowState").toByteArray());      //이전 widget의 toolbar나 menu 상태 등을 불러오기
    //각자 컴퓨터 URL 넣어주어야함
    QString master_url = settings.value("master_url",QString("http://192.168.1.2:11311/")).toString();
    QString host_url = settings.value("host_url", QString("192.168.1.3")).toString();
    //QString topic_name = settings.value("topic_name", QString("/chatter")).toString();
    ui.line_edit_master->setText(master_url);
    ui.line_edit_host->setText(host_url);
    //ui.line_edit_topic->setText(topic_name);
    bool remember = settings.value("remember_settings", false).toBool();
    ui.checkbox_remember_settings->setChecked(remember);
    bool checked = settings.value("use_environment_variables", false).toBool();
    ui.checkbox_use_environment->setChecked(checked);
    if ( checked ) {                                        
    	ui.line_edit_master->setEnabled(false);
    	ui.line_edit_host->setEnabled(false);
    	//ui.line_edit_topic->setEnabled(false);
    }
}
```

+ ### *WriteSettings()*
설정을 저장하는 함수
```c
void MainWindow::WriteSettings() {
    QSettings settings("Qt-Ros Package", "application");                       //setting 명 설정
    settings.setValue("master_url",ui.line_edit_master->text());               //master_url 저장
    settings.setValue("host_url",ui.line_edit_host->text());                   //host_url 저장
    //settings.setValue("topic_name",ui.line_edit_topic->text());
    settings.setValue("use_environment_variables",QVariant(ui.checkbox_use_environment->isChecked()));
    settings.setValue("geometry", saveGeometry());                             //최상위 widget의 geometry 저장
    settings.setValue("windowState", saveState());                             //최상위 위젯의 toolbar, menu 등을 저장
    settings.setValue("remember_settings",QVariant(ui.checkbox_remember_settings->isChecked()));
}
```
+ ### *closeEvent(QCloseEvent \*event)*
닫기 창을 사용자가 눌렀을 때 설정 저장 밑 닫기를 실행하는 함수
```c
void MainWindow::closeEvent(QCloseEvent *event)
{
	WriteSettings();
	QMainWindow::closeEvent(event);
}
```

+ ### *showNoMasterMessage()*
Ros Master를 찾을 수 없을때 실행이 되는 함수.<br> 해당 Message Box를 띄운다.
<br><br>

+ ### *on_button_connect_clicked(bool check)*
connect 버튼이 눌렸을 때 실행이 되는 함수. <br>
ui의 checkbox_use_environment가 체크 되었으면 ui창의 master, host url를 가지고, qnode에서 node를 init하고,<br>
체크가 되어있지 않다면, qnode의 기본 init을 호출하여, application node의 설정을 한다. 
```c
void MainWindow::on_button_connect_clicked(bool check ) {
	if ( ui.checkbox_use_environment->isChecked() ) {
		if ( !qnode.init() ) {
			showNoMasterMessage();
		} else {
			ui.button_connect->setEnabled(false);
		}
	} else {                                           //ui로 입력된 master, host url를 통해, node 설정
		if ( ! qnode.init(ui.line_edit_master->text().toStdString(),
				   ui.line_edit_host->text().toStdString()) ) {
			showNoMasterMessage();
		} else {
			ui.button_connect->setEnabled(false);
			ui.line_edit_master->setReadOnly(true);
			ui.line_edit_host->setReadOnly(true);
			ui.line_edit_topic->setReadOnly(true);
		}
	}
}

```