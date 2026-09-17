## 向きを自動判定してOCR

フレーム内でドキュメントが正立していない（横向き・逆さま）場合でも OCR を通せます。
`app/src/main/java/com/nefrock/edgeocr_example/MainActivity.java` の `doc_orientation8_button` に実装例がありますので、ご参考にしてください。

切り取った領域をモデルに渡す**前に**45度単位で回転させる仕組みです。回転角の決め方は2通りあります。

- **自動判定**: 向き判定モデルが毎フレーム角度を決めます。ドキュメントの向きが事前に分からない場合に使用します
- **固定角度 / フレーム毎の指定**: アプリが角度を渡します。向きが既知の場合や、自前の向き判定を持っている場合に使用します

いずれの場合も**検出結果の座標は回転を打ち消した状態で返ります**。画面に見えているとおりの座標系なので、オーバーレイ描画のコードを変更する必要はありません。判定が 0° と 90° の間で切り替わっても枠が飛びません。

### 自動判定

`ModelSettings` の `OrientationSettings` で有効にします。

```Java
ModelSettings modelSettings = new ModelSettings();
OrientationSettings orientation = modelSettings.getOrientationSettings();
orientation.setAutoDetect(true);
orientation.setNToConfirm(2);
orientation.setCheckAfterFrames(3);
modelSettings.setOrientationSettings(orientation);

// 向き判定モデルを参照する composite は experimental 扱いなので、
// availableModels() ではなく availableModelsWithExperimental() から探す
Model model = null;
for (Model candidate : api.availableModelsWithExperimental()) {
    if (candidate.getUID().equals("model-d256x128_with_orientation")) {
        model = candidate;
        break;
    }
}
api.useModel(model, modelSettings, modelInformation -> { /* ... */ }, errorCallback);
```

モデルの探し方とロードの流れは[モデルのロード](./modelload.md)と同じです。

#### autoDetect
向き判定モデルに毎フレーム角度を決めさせます。**ロードするモデルが向き判定モデルを参照している必要があります**。参照していないモデルで `true` にすると `api.useModel` が失敗します。

現在参照しているのは `model-d256x128_with_orientation` と `model-d320x320_with_orientation` です。

**これらは experimental 扱いです。** 向き判定モデル自体が experimental なため、それを参照する composite も experimental になります。`availableModels()` には現れないので、`availableModelsWithExperimental()` から探してください。

#### nToConfirm
新しい向きを採用するまでに、連続して同じ判定が出る必要があるフレーム数です。1フレームだけ判定が揺れても結果が飛ばないようにするための設定です。**既定値は 2** で、実装例が明示している 2 は既定値と同じです。

大きくすると安定しますが、向きを変えたときの追従が遅くなります。

#### checkAfterFrames
向き判定を実行する間隔（フレーム数）です。**既定値は 1**（毎フレーム判定）で、実装例もこの値を使っています。

間引けば呼び出し回数は減りますが、**1 回あたりの推論はかえって遅くなります**。同じモデルでも、詰めて呼べば数ミリ秒、数百ミリ秒おきに呼ぶと10〜20ミリ秒程度かかります。カメラプレビューのように連続で呼べる場面では、間引かないほうが速いことがあります。

判定の頻度を落としたい理由（消費電力など）がある場合に大きくしてください。

#### executionSettings
向き判定モデルの実行設定です。既定は CPU です。このモデルは小さいため、GPU デリゲートは初期化コストのほうが大きくなります。

### 固定角度で指定する

向きが既知の場合は、判定モデルを動かさずに角度を直接渡せます。

```Java
ModelSettings modelSettings = new ModelSettings();
OrientationSettings orientation = modelSettings.getOrientationSettings();
// 反時計回りに 90 度回転したドキュメントを正立させる場合
orientation.setFixedRotation(Rotation.Rotate90);
modelSettings.setOrientationSettings(orientation);
api.useModel(model, modelSettings, successCallback, errorCallback);
```

`autoDetect` が false のときに `fixedRotation` が適用されます。向き判定モデルを参照していないモデルでも使えます。既定値は `Rotate0`（回転なし）です。

どの値を渡すかは後述の[指定する角度の意味](#指定する角度の意味)を参照してください。

### フレーム毎に指定する

`fixedRotation` はモデルのロード時に決まるため、実行中に変えるにはモデルを再ロードする必要があります。実行中に切り替えたい場合は `ScanOptions` で渡してください。

```Java
ScanOptions options = new ScanOptions();
// このフレームは回転させず、向き判定モデルも動かさない
options.setPostCropRotation(Rotation.Rotate0);
api.scan(image, options);
```

ここで指定した場合は `ModelSettings` の設定より**優先されます**。自動判定を有効にしていても、この指定があるフレームでは**判定モデルを実行しません**。

上の例は `Rotate0` なので「このフレームは自動判定を止める」という指定になります。角度を渡したい場合は `Rotate90` などにしてください（どの値を渡すかは後述の[指定する角度の意味](#指定する角度の意味)を参照）。自前で角度を持っているアプリは、判定のコストを払わずに済みます。

#### 3つの状態があります

**`null` と `Rotate0` は別物です。** 未設定（`null`）が「SDK に任せる」で、`Rotate0` は「回転しないと明示する」指定です。

| `postCropRotation` | 後段回転 | 向き判定モデル |
|---|---|---|
| `null`（既定） | `ModelSettings` に従う | `autoDetect` が true なら**走る** |
| **`Rotate0`** | **なし** | **走らない** |
| `Rotate90` / `Rotate180` / `Rotate270` | その角度 | 走らない |

つまり**フレーム毎に自動判定を止めたいときは `Rotate0` を渡します**。

#### 未指定に戻すには `null` を渡します

```Java
options.setPostCropRotation(Rotation.Rotate0);  // このフレームは判定を止める
options.setPostCropRotation(null);              // 未指定に戻す（判定に任せる）
```

`ScanOptions` を使い回してフレーム毎に切り替えられます。`setPostCropRotation` を一度も呼ばなければ、フィールドの初期値が `null` なので未指定です。

Swift 版の `postCropRotation` は setter を持たず `init` 経由でのみ渡せるため、そちらでは `ScanOptions` を作り直してください。

C API では「未設定」を負の値で表すため、`Rotate0`（= 0）は「指定あり」として扱われます。`ScanOptions` のフィールドは初期値が `null` なので、何もしなければ従来どおり `ModelSettings` の設定に従います。

> [!NOTE]
> フレーム毎に自動判定を**止める**ことはできますが、**始める**ことはできません。`autoDetect = false` でロードすると分類器のインスタンスが存在しないためです。実行中に切り替えたい場合は `autoDetect = true` でロードしておき、止めたいフレームで `Rotate0` を渡してください。

#### 指定する角度の意味

**ドキュメントの向きそのものではなく、それを正立させるために適用する回転**を渡します。方向は時計回りです（libyuv の `RotationMode` と Android の `Matrix.postRotate` に一致）。

| 画面での見え方 | 指定する値 |
|---|---|
| 正立している | `Rotate0` |
| 時計回りに 45 度傾いている | **`Rotate315`** |
| 時計回りに 90 度回転した | **`Rotate270`** |
| 時計回りに 135 度傾いている | **`Rotate225`** |
| 逆さま（180 度） | `Rotate180` |
| 反時計回りに 135 度傾いている | **`Rotate135`** |
| 反時計回りに 90 度回転した | **`Rotate90`** |
| 反時計回りに 45 度傾いている | **`Rotate45`** |

正立以外はすべて直感と逆になるので注意してください。指定するのは「傾き」ではなく「戻すための回転」です。

#### 45 度刻みは 8 クラスの判定モデルが必要です

45 度刻みの値（`Rotate45` / `Rotate135` / `Rotate225` / `Rotate315`）を使うには、8 クラスの向き判定モデルを参照する composite をロードしてください。4 クラスのモデルはサポート対象外で、読み込み時にエラーになります。

`fixedRotation` と `postCropRotation` では判定モデルに関係なく 45 度刻みを指定できます。

**カメラ回転には使えません。** `ScanOptions.setRotation()` やフレームの `rotationDegrees` に 45 度刻みを渡すと例外になります。カメラの向きは 90 度単位でしか来ないためです。

#### カメラ回転とは独立です

`Rotate0` を渡しても、`ScanOptions.setRotation()` やフレームの `rotationDegrees` によるセンサ空間から表示空間への補正は**通常どおり行われます**。後段回転はカメラ回転と合成されるだけで（`compose(rotation, postCropRotation)`）、`Rotate0` なら合成結果がカメラ回転そのものになります。

`CropRect` の解釈も検出座標の返却も表示空間のままで、後段回転の有無に影響されません。

### 注意点

#### CropDetectionFilter とは併用できません
`CropDetectionFilter` はモデル入力の座標系で検出矩形をマッチングするため、回転が入ると解釈がずれます。静かに違う領域を選ぶより明示的に失敗させる方針なので、**併用すると例外になります**。

#### 45 度刻みは無損失ではありません

90 度の倍数は画素の並べ替えなので、回転しても画質は変わりません。**45 度刻みは違います。**

| | 90 度の倍数 | 45 度刻み |
|---|---|---|
| 画質 | 無損失 | 補間でぼける |
| モデルに渡る領域 | 全部 | 内側に収まる部分だけ |
| 検出枠 | 厳密 | 傾いた四角形の**外接矩形** |

領域が小さくなるのは、45 度回転した内容が軸平行の長方形にぴったり収まらないためです。四隅を黒く埋めると検出器がその黒帯を手がかりにしてしまうので、内側に収まる最大の長方形だけを使う設計になっています。

1920x1080 のフレームでの実測値です。

| 回転 | モデル | モデルに渡る領域 | 0 度比 |
|---|---|---|---|
| 0° | `model-d320x320`（1:1） | 1080x1080 | 1.00 |
| 45° | `model-d320x320`（1:1） | 762x762 | 0.71 |
| 0° | `model-d256x128`（2:1） | 1920x960 | 1.00 |
| 45° | `model-d256x128`（2:1） | 1018x508 | 0.53 |

検出枠が膨らむのは、45 度回転を打ち消すと軸平行の枠が傾いた四角形になるためです。返せるのはその外接矩形で、画素換算で最大 √2 倍になります。オーバーレイが実際の文字より緩く見えます。

#### 非正方モデルでは回転時に解像度が落ちます
`model-d256x128` のような非正方（2:1）のモデルを 90° / 270° 回転させると、モデル入力のうち中身を持つ領域が小さくなります。1920x1080 のフレームで 2:1 のモデルの場合、実効解像度は横方向で 1/4 になります。

これは、切り取る領域がプレビューに見えているとおりの形（2:1）で選ばれ、回転後に 1:2 になってモデルの形と合わなくなるためです。切り取る領域を回転で変えてしまうと、判定が揺れたときに読んでいる場所そのものが飛び、プレビューのガイド枠と食い違うため、そうしない設計になっています。

- 正方モデル（`model-d320x320_with_orientation`）では起きません
- 180° 回転でも起きません（縦横が入れ替わらないため）
- 判定が 0° / 180° を返している間はフル解像度です

解像度が必要な場合は、`CropRect` で回転後にモデルの形と一致する領域を明示的に指定してください。1920x1080 で 2:1 のモデルなら、`width` を 0.28125（= 540/1920）、`height` を 1.0 にすると、90° 回転後に 1080x540 となりモデルの形と一致します。この場合はガイド枠もアプリ側で縦長に描いてください。

詳しい規約は SDK の [`sdk/docs/coordinate-system.md`](../../../sdk/docs/coordinate-system.md) にまとめてあります。

#### 向きが切り替わるとトラッキングが一度切れます
向きが切り替わったフレームでは、内部の座標系が回るためトラック ID の対応付けが切れます。`nToConfirm` と `checkAfterFrames` で切り替わりの頻度は抑えられています。
