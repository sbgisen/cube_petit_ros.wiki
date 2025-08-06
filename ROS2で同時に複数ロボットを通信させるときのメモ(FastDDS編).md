## 概要
ROS2 Jazzyで同じROS_DOMAIN_IDを用いて通信する際、多くのノード、トピックの情報が通信されることで、かなりのPCのリソースを割いてしまいます。
その際に最低限のノード・トピックを通信させるように設定します。

<span style="font-size:150%;"><span style="color:#d70910;">よりかんたんに設定できるCYCLONE_DDSをおすすめしています。</span></span>
　※今回はmicro_rosなど特定のパッケージと相性が悪いためFastDDSを使っていますが
 　　Navigationなどは基本CYCLONE_DDS対応です。

`~/.bashrc`にPATHをかくこと
```
export FASTRTPS_DEFAULT_PROFILES_FILE="/home/cube-petit/fastrtps_profile.xml"
```

作成したprofileです。細かく説明していきます。
XXXの部分には使用したいロボット・サーバのIPを書いてください。

```xml
<?xml version="1.0"?>
<profiles xmlns="http://www.eprosima.com/XMLSchemas/fastRTPS_Profiles">
  <transport_descriptors>
    <transport_descriptor>
      <transport_id>udp</transport_id>
      <type>UDPv4</type>
      <interfaceWhiteList>
        <address>192.168.X.XXX</address>
        <address>192.168.X.XXX</address>
        <address>192.168.X.XXX</address>
      </interfaceWhiteList>
    </transport_descriptor>
    <transport_descriptor>
      <transport_id>shm</transport_id>
      <type>SHM</type>
    </transport_descriptor>
    <transport_descriptor>
      <transport_id>udp_local</transport_id>
      <type>UDPv4</type>
      <interfaceWhiteList>
        <address>127.0.0.1</address>
      </interfaceWhiteList>
    </transport_descriptor>
  </transport_descriptors>

  <participant profile_name="udp_share_participant" is_default_profile="true">
    <rtps>
      <userTransports>
        <transport_id>udp</transport_id>
      </userTransports>
      <useBuiltinTransports>false</useBuiltinTransports>
    </rtps>
  </participant>

  <participant profile_name="local_only_participant">
    <rtps>
      <userTransports>
        <transport_id>udp_local</transport_id>
         <transport_id>shm</transport_id>
      </userTransports>
      <useBuiltinTransports>false</useBuiltinTransports>
    </rtps>
  </participant>

</profiles>

```

## 1. CAN通信はlocalにする
```xml
      <interfaceWhiteList>
        <address>192.168.X.XXX</address>
      </interfaceWhiteList>
```
ifconfigからcan0が見えるような状態だと、can0の情報も扱おうとするため大変重くなります。
2台は無理です。
`<interfaceWhiteList>`タグでipだけしてしてあげます。
 
 ## 2. 通信不必要なノードはlocalにする

profileを`udp_share_participant`と`local_only_participant`に分けています。
Node立ち上げ時に何も指定しないと、`udp_share_participant`である
IPで設定されたすべての機器と通信するようになっています。
```xml
  <participant profile_name="udp_share_participant" is_default_profile="true">
```
```xml
  <participant profile_name="local_only_participant">
```

指定の仕方はlaunchだと　**※JAZZY未対応なので※**　Node立ち上げ時にenvを指定してあげる方法になります。なぜか環境変数がとれないので指定してあげます。
```py
import os

Node(
    package='cube_petit_facial_animation',
    executable='animation.py',
    name='animation',
    output='screen',
    env={
        'FASTRTPS_PARTICIPANT_PROFILE': 'local_only_participant',
        'HOME': os.environ.get('HOME', '/home/your_user'),　#これ書き換えてください。
        'PYTHONPATH': os.environ.get('PYTHONPATH', ''),
        'LD_LIBRARY_PATH': os.environ.get('LD_LIBRARY_PATH', ''),
        'AMENT_PREFIX_PATH': os.environ.get('AMENT_PREFIX_PATH', ''),
    }
)

```
launchの方は`PushEnvironmentVariable`がJAZZYで使えないので無理...いい方法有ればおしえてください。

```py
from launch.actions import IncludeLaunchDescription, GroupAction, PushEnvironmentVariable
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch_ros.substitutions import FindPackageShare
import os

GroupAction([
    PushEnvironmentVariable(name='FASTRTPS_PARTICIPANT_PROFILE', value='local_only_participant'),

    IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
...
    ),
])
```


