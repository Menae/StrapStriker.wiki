## **8. 外部デバイス開発の軌跡**

1. 基盤構築期：Arduino Leonardo による入力実験
プロジェクトの原点は、PCと直接通信可能な Arduino Leonardo を用いた、直感的なインターフェースの模索でした。

静電容量タッチの実装: CapacitiveSensor ライブラリを使用し、高抵抗とアルミホイルで「触れる」動作を検知する機構を構築しました。

バイナリ通信の確立: センサーのON/OFF（0か1）をシリアル通信でUnityへ送り、PC上のアプリケーションを動かす基礎を固めました。

2. プラットフォーム刷新期：M5StickC Plus2 への移行
ホテルアンテルームでの展示に伴い、マイコンを M5StickC Plus2 (ESP32) へ刷新しました。

センサーの複合化: 従来のタッチ検知に加え、内蔵の 6軸IMU による姿勢制御と、本体物理ボタンの状態取得を統合しました。

通信の高速化: データ量増大に伴い、ボーレートを 115200bps へ引き上げ、クォータニオンやタッチ情報をカンマ区切りで一括送信する仕様を策定しました。

ライブラリ互換性の克服: CapacitiveSensor がESP32で使えない問題を、標準の touchRead 関数へ移行することで解決し、配線を簡略化しました。

3. 数学的最適化と物理的適合期（最新のデバッグ）
実機でのテストを繰り返す中で、プログラム上の計算と実際の「持ち方」や「感覚」のズレを修正していきました。

姿勢計算の自前実装: ライブラリのバージョン依存によるエラーを避けるため、IMUの生データから直接クォータニオンを算出する数式をコード内に実装し、堅牢性を高めました。

「USB上向き」への座標変換: M5を逆さ（USBを上）に持つスタイルに合わせ、Unity側の Mathf.DeltaAngle の基準を 270度から0度 へ変更。これにより「真っ直ぐ持てば真っ直ぐ立つ」自然な挙動を実現しました。

入力の安定化（スムージング）: 接触センサーの激しいノイズを抑えるため、Unity側で Mathf.Lerp（線形補間） によるフィルターを導入し、誤作動を防止しました。

最終的なArduinoIDEでのコード
#include <M5Unified.h>
#include <BluetoothSerial.h>

BluetoothSerial SerialBT;

const int sendPin = 26;
const int recv1 = 25;
const int recv2 = 32;

void setup() {
    auto cfg = M5.config();
    M5.begin(cfg);

    // Bluetoothデバイス名の設定
    SerialBT.begin("M5StickC_Plus2_BT"); 

    M5.Imu.begin();
    pinMode(sendPin, OUTPUT);
    SerialBT.begin("M5StickC_Plus2_BT");
    M5.Lcd.println("BT Ready..."); // 画面に表示
}

long readCap(int sPin, int rPin) {
    long total = 0;
    int samples = 25; // 100回計測して合計する

    for (int i = 0; i < samples; i++) {
        pinMode(rPin, OUTPUT);
        digitalWrite(rPin, LOW);
        digitalWrite(sPin, LOW);
        delayMicroseconds(5); // 放電

        pinMode(rPin, INPUT);
        digitalWrite(sPin, HIGH);

        long count = 0;
        while (digitalRead(rPin) == LOW && count < 1000) {
            count++;
        }
        total += count; // 合計に加算
    }
    return total;
}

void loop() {
    M5.update();
    if (M5.Imu.update()) {
        float gx, gy, gz, ax, ay, az;
        M5.Imu.getGyro(&gx, &gy, &gz);
        M5.Imu.getAccel(&ax, &ay, &az);

        int buttonState = M5.BtnA.isPressed() ? 1 : 0;
        long t1 = readCap(sendPin, recv1);
        long t2 = readCap(sendPin, recv2);

        // データの文字列を作成
        char buffer[128];
        sprintf(buffer, "%f,%f,%f,%f,%f,%f,%d,%ld,%ld\n", 
                gx, gy, gz, ax, ay, az, buttonState, t1, t2);

        // ★BluetoothがつながっていればBluetoothで送る
        if (SerialBT.connected()) {
            SerialBT.print(buffer);
        }

        // ★USB（シリアルモニタ）には常に送る
        Serial.print(buffer);
    }
    delay(20);
}

最終的な回路図
<img width="471" height="556" alt="M5 drawio" src="https://github.com/user-attachments/assets/7750499d-1584-405c-9a7b-45fe7937b709" />
