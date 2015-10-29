The right sidebar shows a logger output (`rosout` by default). On the left, group names are shown. ROS topics, 
services and parameters can be grouped together for a better overview. This works as follows:
- Every topic, service or parameter name should correspond to `/group-name/element-name` like a URL. Global parameters should have no group name and are shown below the group list on the left side. 
- Every element name should start with a capital letter, as they are shown in the normal view mode. All elements (including the lowercase-names from system services, topics and parameters) can be shown by enabling the `advanced` view mode.

ROS Control Center supports images and camera streams via the `web_video_server` package. If camera and camera info messages are published according to the `web_video_server` standards, the stream is shown with the settings made in `config.json`.

In the right bottom corner, a battery status bar can be shown. Therefore, the battery topic can be adapted in `config.json`.