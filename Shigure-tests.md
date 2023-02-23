# shigureの動作テスト

## shigure_coreの起動

shigure_coreの導入
```shell
cd ~/ros2_ws/src
git clone git@github.com:Rits-Interaction-Laboratory/shigure_core.git
```

shigure_coreのビルド
```shell
cd ~/ros2_ws
colcon build --packages-select shigure_core shigure_core_msgs
```

shigure_coreの実行(bg_subtraction ~ contact_detection)
```shell
cd ~/ros2_ws
. ./install/setup.bash
ros2 launch shigure_core shigure_core_launch.py
```

shigure_coreの実行(record_event) <br>
[shigure_core/shigure_core/shigure_core/nodes/params/record_event_params.yml.sample](https://github.com/Rits-Interaction-Laboratory/shigure_core/blob/master/shigure_core/shigure_core/nodes/params/record_event_params.yml.sample)に習って、<br>
自身の環境にあった`record_event_params.yml`を同フォルダ内に作成してください。 <br>
(record_eventの実行には、[データベースの利用](#データベースの利用)の起動設定が必要です。)
```shell
cd ~/ros2_ws
. ./install/setup.bash
ros2 run shigure_core record_event --ros-args --params-file ~/ros2_ws/src/shigure_core/shigure_core/shigure_core/nodes/params/record_event_params.yml
```

## データベースの利用

データベースの定義は、[shigure_core/resource/db](https://github.com/Rits-Interaction-Laboratory/shigure_core/tree/master/shigure_core/resource/db)に記載 <br>

以下を実行 :

データベースの起動とマイグレーション
```shell
cd shigure_core/resource/db
docker-compose up
```

MySQLへの接続確認 <br>
(local環境でMySQLを実行できる環境が必要です。)
```shell
mysql -h 127.0.0.1 -P 3306 -u shigure -p
```

データをエクスポートする <br>
```shell
 docker exec -it db_db_1 mysqldump shigure -u shigure -pshigure --no-tablespaces --single-transaction > ファイル名.sql
```

1行目に
```
mysqldump: [Warning] Using a password on the command line interface can be insecure.
```
が入っている場合は1行目のみ削除

データをインポートする <br>
```shell
docker exec -i db_db_1 mysql shigure -u shigure -pshigure < ファイル名.sql
```


