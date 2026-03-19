# 3. プロジェクト構造・仕様書

このページでは、リポジトリのフォルダ構成・各システムの仕様をまとめています。  
**ソースコードを触る前に一度確認をお願いします。**

---

## フォルダ構成

主なフォルダの役割をまとめています。どこに何があるかわからなくなったときの道標として活用してください。

```
Assets/
 ┣ Scenes/          # 各シーンファイル（タイトル、ゲームプレイ、リザルト等）
 ┣ _Scripts/        # ソースコード一式
 ┃ ┣ Managers/      # ゲーム進行管理・基盤システム（ArduinoInputManager, StageManager 等）
 ┃ ┣ NPC/           # NPC行動制御関連（NPCController 等）
 ┃ ┣ Player/        # プレイヤー操作関連（PlayerController 等）
 ┃ ┗ Utility/       # その他
 ┣ Animation/       # 各キャラクターのAnimation Controller, Animation Clip
 ┣ Art/             # イラストデータ、画像データ
```

> 💡 新しいスクリプトやアセットを追加する際は、**必ず対応するフォルダに配置してください。**  

---

## 主要システムの概要

本プロジェクトの中核となるスクリプトの概要です。
改修・機能追加を行う前に、関連するシステムの仕様を確認してから作業してください。

### ArduinoInputManager.cs
**自作つり革コントローラーとの通信管理クラス**です。Unity のメインスレッドを阻害しないよう設計された、独自コントローラーとのシリアル通信基盤です。

* シリアル通信処理を**別スレッドに分離**し、メインスレッドへの負荷を排除
* `Mathf.Lerp` によるスムージング処理でハードウェア特有のスパイクノイズを除去
* 再ビルド不要の**外部テキストファイルでポート番号等を設定可能**（展示会場での変更に対応）

📄 [ArduinoInputManager.cs](https://github.com/Menae/StrapStriker/blob/main/Assets/_Scripts/Managers/ArduinoInputManager.cs)

---

### PlayerController.cs
**M5StickCPlus2 のジャイロセンサー（角度・角速度）と 銅線テープ の静電容量センサーを統合**し、つり革の振りがそのままキャラクターの挙動に変換されるコアメカニクスを実装したクラスです。

* `Rigidbody2D` へのトルク（`AddTorque`）入力で振り子運動を制御する**物理ベースのスイング挙動**
* 入力信号が途切れても数フレーム間は判定を維持する（ハードウェアの不安定さをソフトウェア側で吸収）
* 「掴み」「空中移動」「着地」をステートマシンで管理し、状態に応じて `Rigidbody` の制約を動的に切り替える**堅牢な物理制御**

📄 [PlayerController.cs](https://github.com/Menae/StrapStriker/blob/main/Assets/_Scripts/Player/PlayerController.cs)

---

### StageManager.cs
**ゲームの進行を時系列で管理し、環境変化を物理エンジン全体に伝播させる司令塔クラス**です。

* 駅のパラメータ（到着時間・敵出現数・背景画像等）を構造体でリスト管理する**データ駆動設計**（Inspector 上でステージ構成・難易度を直感的に調整可能）
* 「減速→停車→ドア開閉→敵スポーン→加速」の複雑なシーケンスを**コルーチン**（`IEnumerator`）で記述し、可読性を確保
* 電車の加速・減速を物理ベクトル（`CurrentInertia`）として数値化しグローバルに公開。プレイヤー・敵キャラクター全体に**「急ブレーキで体がよろめく」挙動をシステム全体で同期**

📄 [StageManager.cs](https://github.com/Menae/StrapStriker/blob/main/Assets/_Scripts/Managers/StageManager.cs)

<!--
---

## 各画面・システムの仕様一覧

ソースコードを触る前に、関連する仕様を確認してから作業してください。

| 画面 / システム | 仕様の概要・メモ | 該当スクリプト |
| :--- | :--- | :--- |
| タイトル画面 | [記載予定] | `[スクリプト名.cs]` |
| プレイヤー操作 | 物理ベースのスイング・蹴り飛ばし。詳細は上記 PlayerController 参照 | `PlayerController.cs` |
| ステージ進行 | データ駆動型の駅・敵スポーン管理。詳細は上記 StageManager 参照 | `StageManager.cs` |
| コントローラー入力 | Arduino シリアル通信 + Joy-Con ジャイロ統合。詳細は上記 ArduinoInputManager 参照 | `ArduinoInputManager.cs` |
| [〇〇システム] | [記載予定] | `[スクリプト名.cs]` |

> ⚠️ 仕様と実装が乖離している箇所がある場合は、このテーブルに「※要確認」等のメモを残してください。

---

## コーディング規約

チーム内でコードの品質と一貫性を保つためのルールです。新しくコードを書く際は必ず守ってください。

### 命名規則

| 対象 | 規則 | 例 |
| :--- | :--- | :--- |
| クラス名 | PascalCase | `PlayerController` |
| メソッド名 | PascalCase | `MovePlayer()` |
| 変数名（ローカル） | camelCase | `moveSpeed` |
| 定数 | UPPER_SNAKE_CASE | `MAX_PLAYER_COUNT` |
| [その他ルール] | [記載予定] | — |

### その他規約

* [例: public なメソッドには XML コメント（`///`）を必ず記述する]
* [その他コメント・フォーマットに関するルールを記載]

---

## 自作ツール

開発効率化のために制作した独自エディタツールの一覧です。

| ツール名 | 用途 | 使い方 |
| :--- | :--- | :--- |
| [ツール名 A] | [記載予定] | [記載予定] |
-->