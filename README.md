# 『現場で使える製造業の画像検査自動化』全面改訂版の教材

西城戸 亮 著『現場で使える製造業の画像検査自動化：Python／OpenCVで作る実践サンプルと運用ノウハウ』第2版の実習用ファイルです。Pythonの基本操作を理解した読者を対象にしています。

## 書籍（Amazon）

この教材の本：[『現場で使える製造業の画像検査自動化 全面改訂版』](https://www.amazon.co.jp/dp/B0HJYJNHS6)（Kindle版・ペーパーバック、Kindle Unlimited対象）

著者の他の本（製造業の技術書）：

- [『製造業のためのラズパイ画像処理入門』](https://www.amazon.co.jp/dp/B0DK5QL4WJ)：カメラ接続からOK／NG判定、記録・運用まで
- [『ラダー図で学ぶ PLCプログラミング入門』](https://www.amazon.co.jp/dp/B0HRRJFGCT)：ラダーの基本から搬送・位置決め・PID・通信まで
- [『Claude Codeでつくる 製造業の画像検査システム』](https://www.amazon.co.jp/dp/B0HKSG1LWF)：AIに書かせたコードを、テストと実測で確かめる
- [『Pythonで始める 製造DXの実践』](https://www.amazon.co.jp/dp/B0HL5RK5H9)：現場データの収集・見える化から、管理図・異常検知まで

## 教材ZIPをダウンロードする

**[教材ZIPをダウンロード（約218 MB）](https://github.com/sunnishi/opencv-inspection-book-2e-materials/releases/download/v2.9.0/opencv_inspection_code.zip)**

- 最新の教材：v2.9.0（2026年12月18日）
- ファイル名：`opencv_inspection_code.zip`
- [この版の配布ページ](https://github.com/sunnishi/opencv-inspection-book-2e-materials/releases/tag/v2.9.0)

ダウンロードにGitHubアカウントは不要です。配布ページの「Assets」から取得する場合は、`opencv_inspection_code.zip`を選んでください。自動表示される「Source code (zip)」と「Source code (tar.gz)」には、実習用の写真やコード一式は入っていません。

ZIPを展開し、`inspection.py`、`config.json`、`requirements.txt`、`samples`、`lessons`があるフォルダーを開きます。環境によって同名フォルダーが二重になる場合は、これらのファイルがある内側を使います。最初は書籍の「はじめに」のクイックスタートか第5章、教材内の`README.md`に沿って進めてください。

### 以前の版（v2.0.0）

2026年9月15日版の書籍に対応する教材は、[v2.0.0の配布ページ](https://github.com/sunnishi/opencv-inspection-book-2e-materials/releases/tag/v2.0.0)に残しています。v2.1.0はv2.0.0のファイルと結果を変更せずに追加しているため、どちらの版の書籍でもv2.1.0を使えます。

## 収録内容

| 学ぶ内容 | 教材内の場所 |
| --- | --- |
| 第5章：画像読込みから判定・記録までの六段階実習 | `lessons/01〜06` |
| 第5章：USBカメラで撮って判定する実習7 | `lessons/07_camera.py` |
| キズ・異物、個数、幅、位置ずれ、色、QRコードの検査 | `inspection.py`、`config.json`、`samples` |
| 第7章：縦の筋を列の中央値・平均で消す比較 | `streak_experiment.py` |
| 第7章：ヘアラインのある面でシェーディング補正の方法を比べる | `hairline_experiment.py` |
| 第9章：黒地の白い点を数えて上限で判定する比較 | `speck_count_experiment.py` |
| 第11章：色の違う部品を一つのマスタで有無検査する比較 | `part_presence_experiment.py` |
| 第15章：保存した結果をHTMLの一覧にする | `report_html.py` |
| 第20章：実写基板による失敗・改善・評価（三回の改善ラウンド） | `real_case` |
| 第21章と第1・4・6・7・8章の節「実写で確かめる」：木材と半導体の公開データで材質による違いを比べる | `materials_case` |
| 第22章：作業者が間違えない検査画面（運転・履歴・設定の確認） | `screen` |
| 第23章：YOLOで部品を見つけ、数えて判定する（合成画像で従来手法と比べる） | `yolo_case` |
| 27ケースの一括検証と55の自動試験 | `verify.py`、`tests` |
| 書き込み式の帳票 | `templates` |

第20章の実写写真160枚、分割表、固定済み設定・モデル、制作時の保存結果もZIPに収録しています。第21章の木材・半導体の画像は、利用条件と容量の都合でZIPに含めていません。`materials_case/README.md`の手順で配布元から取得します（木材は約620 MB、半導体は約140 MB）。書籍本文のEPUB・PDFは配布物に含みません。

## v2.9.0　基板40枚の判定会議

1. ZIP全体を展開し、`opencv_inspection_code` 内の **boards.html** をブラウザーで開きます。写真フォルダーを移動しないでください。保存結果を読む実習にはPython、カメラ、ネット接続は不要です。
2. 「不一致を保留」にして「共通の見逃し」を選びます。保留は9枚。どちらもOKとした不良5枚がなぜ残るかを考えます。費用は仮の単価による比較です。
3. 同じフォルダーで `python compare_boards.py` を実行すると、保存記録から4案を再集計します。指定環境を用意し、`python compare_boards.py --replay areas.csv` で部位別方式のみを再実行できます。新しい出力名を使います。面積または判定に差がある場合は終了コード1です。例外で停止したときは出力を集計に使わず、原因を取り除いて再実行します。PatchCoreの再推論は行いません。
4. `evaluate.py` は列名を product_id,truth,state の3列に限定し、空の評価、空白だけのID、前後の空白を除くと重なるIDを拒否します。先頭のゼロは残します。v2.8.0の配布物は以前のリリースから取得できます。

## v2.8.0の変更点

- 追加：`yolo_case/`（第23章。トレーのボルト・ナット・ワッシャーの員数を、従来手法とYOLOで比べる。合成画像を作る・学習する・判定を比べる・外径を比べるの4つのプログラムと、筆者の実行結果）
- 追加：`requirements-yolo.txt`（第23章だけで使う。Ultralytics 8.4.123とPyTorch）
- 使っているUltralyticsのライブラリとYOLO11nの重みはAGPL-3.0です。製品に組み込む前にライセンスを確認してください
- 画像（約120 MB）と学習した重みはZIPに入れていません。`yolo_case/README.md`の手順で作り直せます。学習は筆者のApple M1で約45分でした
- これまでの検査コード、実写事例、27ケースの検証は変わりません（自動試験は58件）

## v2.7.0の変更点

- 追加：`screen/inspection_screen.py`（第22章の検査画面。Tkinterで、運転・NGと保留の履歴・設定の確認の三つの画面。判定と保存は`inspection.py`が行う）
- 追加：`screen/screen_before.py`（直す前の画面の例）、`tests/test_screen.py`
- 実行例：`python screen/inspection_screen.py --mode surface --images samples --output screen_results`
- macOSで確認しました。WindowsとLinuxでは動かしていません
- これまでの検査コード、実写事例、27ケースの検証は変わりません（自動試験は58件）

## v2.6.0の変更点

- 追加：`materials_case/`（第21章と、第1・4・6・7・8章の節「実写で確かめる」。木材はKodytek, Bodzas, Bilik（2021）、半導体はKofler, Hasić（2025）のCarinthia-S、どちらもCC BY 4.0）
- 画像は同梱せず、取得用の`fetch_wood.py`と、取得位置・照合値の`selection_wood.json`を収録
- これまでの検査コード、実写事例、27ケースの検証、55件の自動試験は変わりません

## v2.5.0の変更点

- 追加：`part_presence_experiment.py`（第11章の色違い部品の有無検査の比較。合成画像）
- 追加：`tests/test_part_presence.py`（自動試験は55件）
- 更新：`README.md`（実行方法を追加）

## v2.4.0の変更点

- 追加：`hairline_experiment.py`（第7章のヘアラインの比較。合成画像）
- 追加：`tests/test_hairline.py`（自動試験は51件）
- 更新：`README.md`（実行方法を追加）

## v2.3.0の変更点

- 追加：`speck_count_experiment.py`（第9章の白い点の比較。合成画像）
- 追加：`tests/test_speck_count.py`（自動試験は47件）
- 更新：`README.md`（実行方法を追加）

## v2.2.0の変更点

- 追加：`streak_experiment.py`（第7章の筋の比較。合成画像）
- 更新：`README.md`（実行方法を追加）

## v2.1.0の変更点

- 追加：`lessons/07_camera.py`（第5章の実習7：USBカメラ）
- 追加：`report_html.py`（第15章：結果をHTMLの一覧にする）
- 追加：`real_case/run_case_v2.py`、`run_case_v3.py`、`patchcore_case.py`、`download_weights.py`（第20章の改善ラウンド）
- 追加：VisA PCB1の実写110枚（CC BY 4.0。出典とハッシュは`selection_v2.json`・`selection_v3.json`）
- 追加：`requirements-patchcore.txt`（第3ラウンドのPatchCoreを動かす場合だけ必要）
- 自動試験：24件 → 43件
- v2.0.0のファイルと結果は変更していません。

## 実行環境と検証範囲

制作時の環境はmacOS、Python 3.10.19、OpenCV 5.0.0、NumPy 2.2.6です。第20章のPatchCore（任意）はPyTorch 2.14.0、torchvision 0.29.0で確認しました。正確な版は教材内の`environment-tested.json`、検証内容は`VERIFICATION.md`を参照してください。

ResNet18の学習済み重みはZIPに含めていません。PatchCoreを試す場合は`python real_case/download_weights.py`で公式配布元から取得してください。PyTorchがない環境では、PatchCoreの試験は自動でスキップされます。

実写事例の結果は公開画像の画像単位のラベル一致で、失敗の原因や評価方法を学ぶための教材です。工場での性能や採用可否を保証するものではありません。Windows実機、実機カメラ（実習7）、PLC接続は未検証です。

## 正誤表

| 対象の書籍 | 場所 | 誤 | 正 |
| --- | --- | --- | --- |
| 2026年9月15日版 | 第10章「規格境界に確認の帯を設ける」 | 規格の外にある測定値もREVIEWになることの説明がない | 理由と、外側の帯をなくす別の設計を追記（2026年10月18日版） |
| 2026年9月15日版 | 付録D-3 | OpenCVの資料へのリンクが4.x版である理由の説明がない | 動作確認は5.0.0で、本書で使う関数の使い方は両版で共通、と追記 |
| 2026年9月15日版 | 第12章の見出し | Cannyは境界候補を細い線へする | Cannyは境界候補を細い線にする |

## 利用条件と出典

収録コードは、自分の検査に合わせて改変・利用できます。依存ライブラリや別途取得するモデル・データは、それぞれの配布元の条件に従います。

実写画像・公式注釈はVisA、Zou et al.（2022）、CC BY 4.0です。出典、加工内容、条件は、ZIP内の`real_case/ATTRIBUTION.md`、`real_case/LICENSE-DATASET.txt`、`real_case/NOTICE.txt`に記載しています。写真とその加工物を再利用するときは、これらの帰属情報とライセンスを保持してください。

## ダウンロードしたファイルを確認する

[SHA256SUMS.txt](SHA256SUMS.txt)の値と照合できます。ZIP内にはファイルごとの一覧`PACKAGE_MANIFEST.json`も収録しています。

## 質問・不具合の報告

本文の誤りや、教材が動かない場合は、[Issues](https://github.com/sunnishi/opencv-inspection-book-2e-materials/issues)から報告してください。使用OS、Pythonの版、教材の版、実行したコマンド、表示されたメッセージを添えると状況を確認しやすくなります。製品の画像や社内の情報は書き込まないでください。

## 動画で学ぶ

画面の操作を動画で見ながら進めたい方には、著者のUdemy講座「[Codex × OpenCV：画像検査システム開発入門](https://www.udemy.com/course/codex-opencv/)」があります。
