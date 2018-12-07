## 概要
スマートデバイスの加速度センサー機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapideviceorientationondeviceorientation">GET /gotapi/deviceOrientation/onDeviceOrientation</a></td><td>スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapideviceorientationondeviceorientation">PUT /gotapi/deviceOrientation/onDeviceOrientation</a></td><td>スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を通知するイベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapideviceorientationondeviceorientation">DELETE /gotapi/deviceOrientation/onDeviceOrientation</a></td><td>スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を通知するイベントを停止する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapideviceorientationondeviceorientation">GET /gotapi/deviceOrientation/onDeviceOrientation</a>

### 種別
one-shot

### 概要
スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を通知するイベントを取得する。

スマートデバイスでサポートしていないパラメータがある場合には、そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="3">デバイスの向き</td><td>orientation</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="2">インターバル</td><td>interval</td><td>long</td><td>Yes</td><td>インターバル (単位: ミリ秒)</td></tr>
        <tr><td></td><td colspan="2">加速度</td><td>acceleration</td><td>object</td><td>No</td><td>加速度のオブジェクト。</td></tr>
        <tr><td></td><td></td><td colspan="1">x軸成分</td><td>x</td><td>float</td><td>Yes</td><td>x軸方向への加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">y軸成分</td><td>y</td><td>float</td><td>Yes</td><td>y軸方向への加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">z軸成分</td><td>z</td><td>float</td><td>Yes</td><td>z軸方向への加速度（m/s2）。</td></tr>
        <tr><td></td><td colspan="2">重力込みの加速度</td><td>accelerationIncludingGravity</td><td>object</td><td>No</td><td>重力込みの加速度のオブジェクト。</td></tr>
        <tr><td></td><td></td><td colspan="1">x軸成分</td><td>x</td><td>float</td><td>Yes</td><td>x軸方向への重力込みの加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">y軸成分</td><td>y</td><td>float</td><td>Yes</td><td>y軸方向への重力込みの加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">z軸成分</td><td>z</td><td>float</td><td>Yes</td><td>z軸方向への重力込みの加速度（m/s2）。</td></tr>
        <tr><td></td><td colspan="2">角速度</td><td>rotationRate</td><td>object</td><td>No</td><td>角速度のオブジェクト。</td></tr>
        <tr><td></td><td></td><td colspan="1">z軸回り成分</td><td>alpha</td><td>float</td><td>Yes</td><td>z軸回りの角速度(degree/s)。</td></tr>
        <tr><td></td><td></td><td colspan="1">x軸回り成分</td><td>beta</td><td>float</td><td>Yes</td><td>x軸回りの角速度(degree/s)。</td></tr>
        <tr><td></td><td></td><td colspan="1">y軸回り成分</td><td>gamma</td><td>float</td><td>Yes</td><td>y軸回りの角速度(degree/s)。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "orientation" : {
    "acceleration" : {
      "x" : 0.12345678901234566,
      "y" : 0.9876543210987654,
      "z" : 0.24680135792468014
    },
    "rotationRate" : {
      "alpha" : -0.24680135792468014,
      "beta" : 0.12345678901234566,
      "gamma" : -0.9876543210987654
    },
    "accelerationIncludingGravity" : {
      "x" : 0.24680135792468014,
      "y" : 0.12345678901234566,
      "z" : 9.87654321098
    },
    "interval" : 0
  }
}</pre>

## <a id="put-gotapideviceorientationondeviceorientation">PUT /gotapi/deviceOrientation/onDeviceOrientation</a>

### 種別
event

### 概要
スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を通知するイベントを開始する。

スマートデバイスでサポートしていないパラメータがある場合には、そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

### イベント
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="3">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="3">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">デバイスの向き</td><td>orientation</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="2">インターバル</td><td>interval</td><td>long</td><td>Yes</td><td>インターバル (単位: ミリ秒)</td></tr>
        <tr><td></td><td colspan="2">加速度</td><td>acceleration</td><td>object</td><td>No</td><td>加速度のオブジェクト。</td></tr>
        <tr><td></td><td></td><td colspan="1">x軸成分</td><td>x</td><td>float</td><td>Yes</td><td>x軸方向への加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">y軸成分</td><td>y</td><td>float</td><td>Yes</td><td>y軸方向への加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">z軸成分</td><td>z</td><td>float</td><td>Yes</td><td>z軸方向への加速度（m/s2）。</td></tr>
        <tr><td></td><td colspan="2">重力込みの加速度</td><td>accelerationIncludingGravity</td><td>object</td><td>No</td><td>重力込みの加速度のオブジェクト。</td></tr>
        <tr><td></td><td></td><td colspan="1">x軸成分</td><td>x</td><td>float</td><td>Yes</td><td>x軸方向への重力込みの加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">y軸成分</td><td>y</td><td>float</td><td>Yes</td><td>y軸方向への重力込みの加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">z軸成分</td><td>z</td><td>float</td><td>Yes</td><td>z軸方向への重力込みの加速度（m/s2）。</td></tr>
        <tr><td></td><td colspan="2">角速度</td><td>rotationRate</td><td>object</td><td>No</td><td>角速度のオブジェクト。</td></tr>
        <tr><td></td><td></td><td colspan="1">z軸回り成分</td><td>alpha</td><td>float</td><td>Yes</td><td>z軸回りの角速度(degree/s)。</td></tr>
        <tr><td></td><td></td><td colspan="1">x軸回り成分</td><td>beta</td><td>float</td><td>Yes</td><td>x軸回りの角速度(degree/s)。</td></tr>
        <tr><td></td><td></td><td colspan="1">y軸回り成分</td><td>gamma</td><td>float</td><td>Yes</td><td>y軸回りの角速度(degree/s)。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "deviceorientation",
  "attribute" : "ondeviceorientation",
  "orientation" : {
    "acceleration" : {
      "x" : 0.12345678901234566,
      "y" : 0.9876543210987654,
      "z" : 0.24680135792468014
    },
    "rotationRate" : {
      "alpha" : -0.24680135792468014,
      "beta" : 0.12345678901234566,
      "gamma" : -0.9876543210987654
    },
    "accelerationIncludingGravity" : {
      "x" : 0.24680135792468014,
      "y" : 0.12345678901234566,
      "z" : 9.87654321098
    },
    "interval" : 100
  }
}</pre>

## <a id="delete-gotapideviceorientationondeviceorientation">DELETE /gotapi/deviceOrientation/onDeviceOrientation</a>

### 種別
event

### 概要
スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を通知するイベントを停止する。

スマートデバイスでサポートしていないパラメータがある場合には、そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>
