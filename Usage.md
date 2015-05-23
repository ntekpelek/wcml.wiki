###  Boot into wcml

Plug in prepared USB drive. Change setting of BIOS or invoke boot medium selection dialog to let your system boot WCML from inserted USB drive.

![Boot WCML](https://github.com/ntekpelek/wcml/blob/master/media/boot-usb.png)

###  Connect to AP

![Connet to WiFi network](https://github.com/ntekpelek/wcml/blob/master/media/connect.png)

Use _network-manager_ to connect to your AP when system is booted to LXDE environment ( wcml-test is just an example ). If network is password protected you will be asked for password.

###  Start wcml

Shortcut to _chromium_ browser called WCML App is on your desktop. 

###  Start survey

Once _chromium_ is started Wifi Coverage Mapper Live app will show. 

![Main page ](https://github.com/ntekpelek/wcml/blob/master/media/main-ui.png)

By default, survey is called **example** (1), you can change it by clicking on \[change name\] (2) link.
Presented floorplan (3) is just an example, you can provide your own in JPEG/PNG format by clicking \[set floorplan\] (5). Clicking \[reset app\] (6) will clear settings and restore defaults, while \[help\] (7) will bring you to this page ( if you have Internet connectivity ). 

Most important button is \[start survey\] (4) which will start coverage mapping.

### Coverage measurements

![Surveying](https://github.com/ntekpelek/wcml/blob/master/media/do-survey-1.png)

Most of interactions with app is done by keyboard. You can move \[back\] (1) if you want to return to main screen. (2) is your main working area, (3) allow monitoring of signal level. Below is all keys
which can be used:

* **_arrow keys_** or VIM **_hjkl_** - move your position on floorplan ( marked by viewfinder )
* **_shift_** /  **_ctrl_** - speed up / slow down movements 
* **_enter_** or **_i_** - save value of signal level on floorplan
* **_a_** - save AP position
* **_z_** - change zoom level
* **_g_** - generate heatmap
* **_v_** / **_V_** - decrease / increase opacity of heatmap ( must be generated )
* **_r_** - reset survey, will delete heatmap remove all points and position of AP

![Done](https://github.com/ntekpelek/wcml/blob/master/media/do-survey-2.png)

Once you have gathered enough points you can generate heatmap, after that click **Generate deliverables** to compile Zip file containing your floorplan, heatmap and points in the form of HTML page. Link to download will became available once you click.