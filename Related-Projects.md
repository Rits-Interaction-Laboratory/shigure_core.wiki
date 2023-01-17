# 関連プロジェクト
ここではShigure関連プロジェクトの概要とリポジトリについて説明します。(一部privateリポジトリを含んでいます。)

## イベント検知
Shigureプロジェクト本体です。
詳細なシステム構成は、[こちら](https://github.com/Rits-Interaction-Laboratory/shigure_core/wiki/System-structure)で確認してください。 <br>
以下がShigureの起動に必要なリポジトリです。

イベント検知
- [shigure_core](https://github.com/Rits-Interaction-Laboratory/shigure_core)

カメラ
- [rs_ros2_python](https://github.com/Rits-Interaction-Laboratory/rs_ros2_python)

人物骨格推定
- [openpose_ros2](https://github.com/Rits-Interaction-Laboratory/openpose_ros2)
  - (docker環境 : [open_pose_ros2_docker](https://github.com/Rits-Interaction-Laboratory/openpose_ros2_docker))

人物領域推定
- [people_detection_ros2](https://github.com/Rits-Interaction-Laboratory/people_detection_ros2)
  - (docker環境 : [people_detection_ros2_docker](https://github.com/Rits-Interaction-Laboratory/people_detection_ros2_docker))


## ROS1との両立
ShigureはROS2によって構築されていますが、後述する[MR空間での利用](#MR空間での利用)等ではROS1形式のmessage, serviceを利用しています。 <br>
そのため、以下リポジトリにてROS1、ROS2情報の相互変換を行っています。

- [ros2-ros1-hololens-bridge](https://github.com/Rits-Interaction-Laboratory/ros2-ros1-hololens-bridge)

また、変換時に用いるROS1版のcustom messages, servicesは以下のリポジトリです。

- [shigure_ros1_msgs](https://github.com/Rits-Interaction-Laboratory/shigure_ros1_msgs)
- [shigure_ros1_srvs](https://github.com/Rits-Interaction-Laboratory/shigure_ros1_srvs)


## MR空間での利用
Shigureで得た情報を基に、Mixed Reality空間で室内で起こったイベントの閲覧、仮想操作を行います。 <br>
記録したイベント情報をMR HMD上で利用するためにROS2 Serviceを用いています。

- [associated_event_info](https://github.com/Rits-Interaction-Laboratory/associated_event_info)
- [shigure_event_playback](https://github.com/Rits-Interaction-Laboratory/shigure_event_playback)

また、MR HMD上でイベント閲覧、仮想操作を行うために作成しているリポジトリは以下になります。

- [ASA_Human_View](https://github.com/Rits-Interaction-Laboratory/ASA_Human_View)

## 各機能を利用する際の補助ツール
Shigureの機能が多くなってきたため、これらを起動するためのシェルスクリプトを用意しました。 <br>

- [shigure_tools](https://github.com/Rits-Interaction-Laboratory/shigure_tools)