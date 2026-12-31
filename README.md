# MiniMax H3 Music Video Studio

楽曲と参照画像を用意し、専用の **H3 Music Video Scene Editor** でシーンを設定して、ComfyUIでミュージックビデオ（MV）を生成するワークフローです。

- MiniMax-H3 REF2VA専用・24 fps
- 1 Partあたり最大7 Clip・複数Partでは各Part最大60秒、終了秒を個別に指定可能
- 歌唱、イメージ映像、セリフ・効果音を含むシーンを組み合わせ可能
- 長い楽曲は複数Partに分けて生成し、Scene Editorで結合

## 目次

- [ワークフローの取得](#files)
- [必須カスタムノードと導入方法](#custom-nodes)
- [モデルのダウンロードと配置先](#models)
- [総合操作手順](#operation)
  - [Scene Editorでの操作](#scene-editor)
  - [ComfyUIワークフローでの操作](#workflow)
  - [複数Partの生成・結合](#merge)
- [画質設定と生成のヒント](#quality)
- [プロジェクトの保存と管理](#project)
- [困ったとき](#troubleshooting)

<a name="files"></a>
## 1. ワークフローの取得

GitHubからワークフロー **`MiniMax_H3_Music_Video_Studio.json`** をダウンロードします。

続いて、下記の手順に従ってカスタムノードの導入とモデルのダウンロード・配置を行います。

Windows向けの手順です。MiniMax-H3、SAM3.1、Model Sparse Attentionに対応するComfyUIが動作している環境を使用します。

<a name="custom-nodes"></a>
## 2. 必須カスタムノードと導入方法

導入済みのノードは再インストールする必要はありません。未導入のものだけを追加してください。

### 2-1. ComfyUI-Managerから導入するノード

ComfyUI-ManagerのCustom Nodes Managerで以下のノードを検索し、インストールします。

| カスタムノード | 用途 | 配布元 |
| --- | --- | --- |
| ComfyUI-KJNodes | 各種制御・音声、MiniMax-H3関連処理 | [GitHub](https://github.com/kijai/ComfyUI-KJNodes) |
| ComfyUI-DaSiWa-Nodes | Latent Upscale / Pass2関連 | [GitHub](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes) |
| ComfyUI_Nvidia_VFX_Nodes | RTX VSRによる映像アップスケール | [GitHub](https://github.com/Comfy-Org/ComfyUI_Nvidia_VFX_Nodes) |
| ComfyUI-MelBandRoFormer | 楽曲からのボーカル分離 | [GitHub](https://github.com/kijai/ComfyUI-MelBandRoFormer) |

### 2-2. GitHubから導入するノード

以下のノードは `git clone` で導入します。

#### インストールの準備

Gitを使用できる環境で、ComfyUIを終了し、コマンドプロンプトを開きます。使用している環境に該当するコマンドを実行してください。記載のパスは例です。実際のインストール先に変更します。

**Stability Matrix**

```bat
cd /d "D:\StabilityMatrix\Data\Packages\ComfyUI"
call venv\Scripts\activate.bat
cd custom_nodes
```

**通常のComfyUI（単体インストール・仮想環境を使用している場合）**

```bat
cd /d "D:\ComfyUI"
call venv\Scripts\activate.bat
cd custom_nodes
```

※ 仮想環境のフォルダー名が異なる場合は読み替えてください。

**通常のComfyUI（Windows Portable版）**

```bat
cd /d "D:\ComfyUI_windows_portable\ComfyUI\custom_nodes"
```

以降は、このコマンドプロンプトで未導入のノードごとにコマンドを実行します。パッケージの導入は使用中のComfyUIのPython環境で行います。

#### ① ComfyUI-MiniMax-H3-Integrated

H3の共通制御・低RAM処理・画質補正制御。既存のComfyUI-MiniMax-H3-Integratedをそのまま使用します。

**Stability Matrix・仮想環境を使用する通常版**

```bat
git clone https://github.com/fukkun2705-commits/ComfyUI-MiniMax-H3-Integrated.git
python -m pip install -r ComfyUI-MiniMax-H3-Integrated\requirements.txt
```

**Windows Portable版**

```bat
git clone https://github.com/fukkun2705-commits/ComfyUI-MiniMax-H3-Integrated.git
..\..\python_embeded\python.exe -m pip install -r ComfyUI-MiniMax-H3-Integrated\requirements.txt
```

#### ② ComfyUI-H3-Motion-Context-MultiRef

前Clipの動作・映像を継続するノード

**全環境共通**

```bat
git clone https://github.com/seitanism/ComfyUI-H3-Motion-Context-MultiRef.git
```

#### ③ ComfyUI-H3-FaceRefine

顔補正ノード

**Stability Matrix・仮想環境を使用する通常版**

```bat
git clone https://github.com/Carasibana/ComfyUI-H3-FaceRefine.git
python -m pip install -r ComfyUI-H3-FaceRefine\requirements.txt
```

**Windows Portable版**

```bat
git clone https://github.com/Carasibana/ComfyUI-H3-FaceRefine.git
..\..\python_embeded\python.exe -m pip install -r ComfyUI-H3-FaceRefine\requirements.txt
```

#### ④ ComfyUI-H3-FaceRefine-Plus

FaceRefine用の追加ノード（FaceRefine本体も必要です）

**Stability Matrix・仮想環境を使用する通常版**

```bat
git clone https://github.com/AnniCodex/ComfyUI-H3-FaceRefine-Plus.git
python -m pip install -r ComfyUI-H3-FaceRefine-Plus\requirements.txt
```

**Windows Portable版**

```bat
git clone https://github.com/AnniCodex/ComfyUI-H3-FaceRefine-Plus.git
..\..\python_embeded\python.exe -m pip install -r ComfyUI-H3-FaceRefine-Plus\requirements.txt
```

#### ⑤ ComfyUI-H3-MV-SceneEditor

Scene Editor・プロジェクト読込ノード

**全環境共通**

```bat
git clone https://github.com/fukkun2705-commits/ComfyUI-H3-MV-SceneEditor.git
```

旧版のScene Editorを導入済みの場合は、ComfyUIを終了し、使用中のComfyUIの `custom_nodes` フォルダーで次のコマンドを実行してください（git cloneで導入した場合）。

```bat
git -C ComfyUI-H3-MV-SceneEditor pull
```

ZIP等で手動導入した場合は、最新版のScene Editorのファイルを既存のフォルダーに上書きしてください。ComfyUI再起動後、Scene Editorを開いてCtrl+F5で更新します。「次のPartを追加」が表示されれば新しい操作方式です。

#### ⑥ ComfyUI-H3-MV-FinalFit

映像と楽曲の尺を合わせるノード

**全環境共通**

```bat
git clone https://github.com/fukkun2705-commits/ComfyUI-H3-MV-FinalFit.git
```

<a name="models"></a>
## 3. モデルのダウンロードと配置先

ファイル名をクリックすると、モデルファイルのダウンロードが開始されます。各モデルの下に、環境別の配置先を記載しています。**使用している環境に対応するフォルダーにだけ配置してください。複数の場所にコピーする必要はありません。**

- **Stability Matrix**：共有モデルの利用を基本とし、`Data/Models/` 以下の対応する共有フォルダーに配置します。複数のComfyUI環境を使用する場合も、対応するモデルを共有することで同じファイルを環境ごとに導入する必要がなく、ディスク容量を節約できます。共有モデルの保存先を別ドライブなどに設定している場合は、実際の共有モデルフォルダーに読み替えてください。
- **通常のComfyUI（単体インストール・Portable版）**：`ComfyUI/models/` 以下に配置します。

※ Stability Matrixで共有モデルを使用しない設定にしている場合に限り、`Data/Packages/ComfyUI/models/` 以下へ、通常のComfyUIと同じフォルダー構成で配置してください。2D Latent Upscalerについては、モデル個別の説明を参照してください。

`Data/Packages/ComfyUI/` の `ComfyUI` は使用中のパッケージ名です。複数のComfyUIをインストールしている場合は、実際に起動するパッケージのフォルダー名に読み替えてください。

各モデルの下に記載した標準フォルダーに配置します。モデル名ごとのサブフォルダーを作成する必要はありません。対応する標準フォルダーが存在しない場合に限り作成してください。

### 3-1. 基本生成用モデル

Diffusion ModelはFusedモデルが既定です。通常のREF2VAモデルを使用する場合は、通常モデルも取得し、ワークフローのDiffusion Modelで切り替えます。両方のモデルを必ずダウンロードする必要はありません。

#### REF2VA・Fused（既定）

[minimax_h3_fused_refdelta_r1024_turbo8_mystic07_int8_convrot.safetensors](https://huggingface.co/MATLOWAI/minimax-h3-fused-turbo-int8-convrot/resolve/main/diffusion_models/minimax_h3_fused_refdelta_r1024_turbo8_mystic07_int8_convrot.safetensors?download=true)

- **Stability Matrix（共有モデル）**：`Data/Models/DiffusionModels/`
- **通常のComfyUI**：`ComfyUI/models/diffusion_models/`

#### REF2VA・通常モデル（任意）

[minimax_h3_ref2va_pruned_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors?download=true)

- **Stability Matrix（共有モデル）**：`Data/Models/DiffusionModels/`
- **通常のComfyUI**：`ComfyUI/models/diffusion_models/`

#### テキストエンコーダー

[qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors?download=true)

- **Stability Matrix（共有モデル）**：`Data/Models/TextEncoders/`
- **通常のComfyUI**：`ComfyUI/models/text_encoders/`

#### 映像VAE

[minimax_h3_sol_vae_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_sol_vae_int8_convrot.safetensors?download=true)

- **Stability Matrix（共有モデル）**：`Data/Models/VAE/`
- **通常のComfyUI**：`ComfyUI/models/vae/`

#### 音声VAE

[minimax_h3_audio_vae_fp32.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors?download=true)

- **Stability Matrix（共有モデル）**：`Data/Models/VAE/`
- **通常のComfyUI**：`ComfyUI/models/vae/`

#### ボーカル分離

[MelBandRoformer_fp16.safetensors](https://huggingface.co/Kijai/MelBandRoFormer_comfy/resolve/main/MelBandRoformer_fp16.safetensors?download=true)

- **Stability Matrix（共有モデル）**：`Data/Models/DiffusionModels/`
- **通常のComfyUI**：`ComfyUI/models/diffusion_models/`

### 3-2. 画質向上用モデル

#### Latent Upscale（2Dモデル）

[minimax_h3_latent_upscaler_2d_conv_v1_fp16.safetensors](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler/resolve/main/minimax_h3_latent_upscaler_2d_conv_v1/minimax_h3_latent_upscaler_2d_conv_v1_fp16.safetensors?download=true)

- **Stability Matrix（基本の配置先）**：`Data/Packages/ComfyUI/models/latent_upscale_models/`
- **通常のComfyUI**：`ComfyUI/models/latent_upscale_models/`

> **2D Latent Upscalerの配置先について（Stability Matrix）**
>
> 使用中のComfyUIパッケージ内の `models/latent_upscale_models/` に配置するのが基本です。共有モデル設定が分からない場合も、上記の基本の配置先に置いてください。
>
> Configuration（設定ファイルによる共有）で `latent_upscale_models` の共有設定に対応している環境では、`Data/Models/LatentUpscaleModels/` も利用できます。どちらか一方に配置し、ComfyUIを再起動してLatent Upscaleのモデル選択欄にファイル名が表示されることを確認してください。

#### Face Refine用SAM3.1

[sam3.1_multiplex_fp16.safetensors](https://huggingface.co/Comfy-Org/sam3.1/resolve/main/checkpoints/sam3.1_multiplex_fp16.safetensors?download=true)

- **Stability Matrix（共有モデル）**：`Data/Models/StableDiffusion/`
- **通常のComfyUI**：`ComfyUI/models/checkpoints/`

#### 顔検出

[face_yolov8m.pt](https://huggingface.co/Bingsu/adetailer/resolve/main/face_yolov8m.pt?download=true)

- **Stability Matrix（共有モデル）**：`Data/Models/Ultralytics/bbox/`
- **通常のComfyUI**：`ComfyUI/models/ultralytics/bbox/`

#### 人物セグメンテーション

[person_yolov8m-seg.pt](https://huggingface.co/Bingsu/adetailer/resolve/main/person_yolov8m-seg.pt?download=true)

- **Stability Matrix（共有モデル）**：`Data/Models/Ultralytics/segm/`
- **通常のComfyUI**：`ComfyUI/models/ultralytics/segm/`

Stability Matrixのモデル共有設定は、[公式の共有フォルダー解説](https://docs.lykos.ai/stability-matrix/advanced/shared-folders.html)を参照してください。共有モデルが表示されない場合は、パッケージのModel Sharing設定と実際のモデル保存先を確認します。

画質向上機能は任意ですが、OFFの場合でもワークフロー読込時・実行前チェックでモデル選択欄が必要になることがあるため、上記のモデルも準備しておくことを推奨します。RTX VSR用の別途ダウンロードするH3モデルはありません。

### 3-3. 配置後の確認

ComfyUIを起動し、ダウンロードしたワークフローJSONを開きます。Missing Nodesが表示される場合は、不足しているノードを導入してください。

初回は各モデルローダーで、配置したモデルを選択します。モデルを別のサブフォルダーに整理している場合も、実際の配置先のモデルを選択してください。

<a name="operation"></a>
## 4. 総合操作手順

**Scene Editorでプロジェクト作成 → ComfyUIにパスを設定 → Scene Editorで楽曲・シーンを設定して保存 → ComfyUIで生成 → 複数Partの場合は結合** という流れです。

初回は短い楽曲範囲（例：10秒程度、2 Clip）で試し、問題なく動作することを確認してから長い作品に進むことを推奨します。

<a name="scene-editor"></a>
### 4-1. Scene Editorでの操作

#### ① Scene Editorを開く

ComfyUIを起動した状態で、ブラウザーで次のURLを開きます。

[http://127.0.0.1:8188/api/h3-mv-scene-editor](http://127.0.0.1:8188/api/h3-mv-scene-editor)

ComfyUIのポート番号が8188以外の場合は置き換えてください。ComfyUI本体は閉じずに、別タブでScene Editorを使用します。

#### ② 新規プロジェクトを作成し、ComfyUIと連携する

1. 「プロジェクト名」を入力します。初回の既定候補は `MV_001` です。
2. 「新規」を押します。
3. 画面下部の「ComfyUIとの連携」にある「パスをコピー」を押します。
4. ComfyUIに戻り、グループ **01 MV PROJECT / INITIAL SETTINGS** の `MV PROJECT JSON PATH — paste from editor` に、コピーしたパスを貼り付けます。
5. Scene Editorに戻り、楽曲や各Clipの設定に進みます。

パスの例：

```text
H3_MV_Projects/MV_001/mv_project.json
```

既存の作品を使用する場合は「保存済みプロジェクト」で選択し、「読込」を押した後、同じようにパスを設定します。

プロジェクト名には半角英数字、`_`、`-`（1〜64文字）を使用します。同じプロジェクトを使用している間はパスの設定し直しは不要です。

#### ③ 楽曲を設定する

- 「Master Song」で楽曲を選択します。新しい楽曲を使うには右の「追加」を押してアップロードします。
- 「開始（秒）」「終了（秒）」でMVに使用する範囲を指定します。
- 楽曲の末尾まで使用するときは「曲末まで」をONにします。
- 「Final Clip Auto Fit」は通常ONのまま使用します。最後のClipを残りの曲尺に合わせます。

楽曲はWAV、MP3等を使用できます。

#### ④ 必要に応じてPartを追加する

1 Partは最大7 Clipです。長い楽曲はPartごとに終了秒を指定し、「次のPartを追加」で分けて生成できます。複数Partの場合は1 Part最大60秒、最大64 Partです。短い楽曲なら1 Partのまま進めます。

1. Part 1の「開始（秒）」を設定し、「曲末まで」をOFFにして「終了（秒）」を入力します（小数入力可）。
2. 「次のPartを追加」を押します。Part 2に自動で切り替わり、開始秒はPart 1の終了位置から自動設定されます。
3. Part 3以降が必要な場合は、最終Partで「曲末まで」をOFFにし、終了秒を指定して同じ操作を繰り返します。終了秒はPartの長さではなく、楽曲の先頭からの位置です。
4. 最終Partは、残りが60秒以内であれば「曲末まで」をONにするか、使用したい終了秒を指定します。

例：46.4秒の楽曲を、Part 1が約20.3秒、Part 2が約10秒、Part 3が残りの約16.1秒になるように分ける場合。

| Part | 開始（秒） | 終了（秒）の指定 | 指定尺（補正前） |
| --- | --- | --- | --- |
| Part 1 | 0 | 20.3 | 20.3秒 |
| Part 2 | 自動 | 30.3 | 10.0秒 |
| Part 3 | 自動 | 曲末まで | 16.1秒 |

Part間の境界は、音声サンプルと24 fpsのフレームの両方に一致する位置へ自動補正されます。補正後の秒数は画面で確認できます。例えば48,000 Hzの楽曲では、20.3秒が20.292秒に補正される場合があります。複数PartではFinal Clip Auto FitはON固定です。

- 追加時は既存Partのシーン設定を保持します。新しいPartは未設定のシーンとなり、終了位置の初期値は曲末または開始から60秒後です。
- 「生成対象Part」で編集・生成したいPartを選択します。さらにPartを追加する場合は最終Partを選択してください。
- 「前Partのシーン設定をコピー」で直前のPartの設定を引き継げます。コピー後は新しいPartの尺とシーン内容を確認してください。
- 途中のPartの終了秒を変更すると、次のPartの開始秒も連動します。変更した範囲のClip構成を確認し、生成済みの場合は尺が変わったPartを再生成してください。
- 「1 Partに戻す」は現在のPart以外のシーン設定が失われるため、必要な場合だけ使用します。

Part間は独立した生成です。動作継続の設定は同じPart内のClip間に有効です。

#### ⑤ タイムラインを設定する

「Clip数」で1〜7 Clipを選びます。

- 「均等配置」：現在のClip数で楽曲範囲を均等に配置します。
- 「尺に合わせて配置」：曲尺に応じてClip数・配置を自動調整します。
- タイムラインの境界を調整したり、各ClipのDurationを指定したりして、楽曲の展開に合わせます。
- タイムラインの楽曲プレビューで、歌唱の開始・終了、間奏や切替位置を確認します。

通常のClip指定尺は1〜15秒です。H3の生成フレーム数に合わせて実際の尺は調整されます。Final Clip Auto FitがONの場合、最後のClipの有効な尺が収まるように前のClipの長さを調整してください。複数PartではFinal Fitを使用します。

#### ⑥ 各ClipのScene Typeを選択する

| Scene Type | 使い方 | 生成時の音声・完成MV |
| --- | --- | --- |
| Performance — 歌唱シーン | 歌う人物、リップシンクの必要な映像 | ボーカル分離音声または元楽曲を入力。完成MVには元楽曲を使用 |
| Story — イメージシーン | 歌唱を伴わない風景、演技、物語映像 | 生成時は無音。完成MVには元楽曲を使用 |
| Story + Audio — セリフ・効果音あり | セリフ、歓声、拍手、雨音、足音等が必要な映像 | 映像と音声を生成し、元楽曲と指定音量で合成 |

Story + Audioを選択した場合、「楽曲音量」と「セリフ・効果音音量」を調整できます（初期値35%／100%）。

例：歌唱が終わった後、出演者を映したまま会場の歓声を入れて締める場合、歌唱の最後にClipを区切り、次のClipをStory + Audioにします。歓声を音声として指定し、観客を画面に映す必要はありません。

Story + AudioはH3が音声も生成するため、意図しないBGMが混ざる場合があります。プロンプトで必要な音だけを明示し、例えば `No background music, no musical score. Only the audience cheering and clapping.` と指定します。ただし生成モデルが完全に従うことを保証するものではありません。

#### ⑦ Scene Transitionを選択する

- **New Shot**：新しいカメラ構図、別の場所やシーンへ切り替える場合。
- **Continue**：直前のClipの映像・動きを引き継ぎ、連続した動作を描く場合。

Continueは同一Part内の直前Clipから22フレームのMotion Contextを引き継ぎます。接続時に重複分を除きます。各Partの最初のClip、およびStory + AudioはNew Shot固定です。

#### ⑧ 動画生成プロンプトと参照画像を設定する

左側のClip一覧から各Clipを選び、右側で設定します。

- 動画生成プロンプト：人物、動作、表情、歌唱の有無、カメラ、背景、必要な音声を指定します。英語プロンプトを推奨します。
- 参照画像：既存の画像を選択して「追加」、または「画像アップロード」で登録します。1 Clipに1〜9枚を設定できます。
- 同じ人物・場所を続けて描くときは「前Clipのプロンプトをコピー」「前Clipの参照画像をコピー」を活用し、変わる部分だけを修正します。

画像の例：主人公のキャラクター設定画、全身画像、背景・場所の画像。

#### ⑨ プロジェクトを保存する

1. 生成したい「生成対象Part」を確認します。
2. 画面右上の「プロジェクト保存」を押します。
3. ComfyUIに戻ります。

設定を変更した場合は、生成前に「プロジェクト保存」を押してください。

<a name="workflow"></a>
### 4-2. ComfyUIワークフローに戻ってからの操作

#### ① 解像度とSeedを設定する

**01 MV PROJECT / INITIAL SETTINGS** の `Resolution` でアスペクト比と生成解像度を設定します。初期設定は9:16、0.20MPです。制作する映像のアスペクト比と解像度に合わせて変更します。Seed（全Clip共通）も必要に応じて変更できます。

#### ② ボーカル分離を設定する

**02 VOCAL SEPARATION** の `Use Vocal Separation` を設定します。

- ON / true：元楽曲からボーカルを分離し、歌唱シーンの生成に使用します（既定）。
- OFF / false：元楽曲全体を歌唱シーンの生成に使用します。

完成MVのPerformanceおよびStoryの音声は元楽曲です。ボーカル分離後の音声に置き換わるわけではありません。Story + AudioはそのClipの音量設定に従って合成されます。

#### ③ モデル・Stepsを設定する

**03 MODEL / LoRA / STEPS** で、導入したモデルを確認します。

| ノード | 設定 |
| --- | --- |
| Diffusion Model | `minimax_h3_fused_refdelta_r1024_turbo8_mystic07_int8_convrot.safetensors`（既定） |
| Text Encoder | `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` |
| Video VAE | `minimax_h3_sol_vae_int8_convrot.safetensors` |
| Audio VAE | `minimax_h3_audio_vae_fp32.safetensors` |
| Load LoRA | バイパス（無効）のまま |
| Basic Scheduler — Pass1 Steps | 4（既定） |

通常のREF2VAモデルを使用する場合は、Diffusion Modelで `minimax_h3_ref2va_pruned_int8_convrot.safetensors` に切り替えます。モデルや生成結果に応じてStepsを調整します。

#### ④ 画質補正を設定する

**05 QUALITY CONTROL** で必要な機能を有効化します。初回検証ではすべてOFFで構いません。

- Use Latent Upscale + Pass2
- Use Face Refine
- Use RTX VSR

詳しくは[画質設定](#quality)を参照してください。

#### ⑤ 生成する

ComfyUIの実行ボタン（Queue / Run）を押します。

Scene Editorで選択・保存されたPartのClip設定を読み込み、必要なClipだけを生成し、映像と楽曲を合わせてPart動画を出力します。

出力先はプロジェクト名とPart番号に応じて自動設定されます。

出力例：

```text
ComfyUI/output/video/MiniMax_H3_MusicVideo/MV_001/
└─ Part_001_00001_.mp4
```

1 Part構成なら、この動画が完成MVです。動画を再生して映像・歌唱の同期・音量を確認してください。

<a name="merge"></a>
### 4-3. 複数Partの生成・結合

1. 「生成対象Part」でPart 1を選択し、「プロジェクト保存」してComfyUIで生成を開始します。
2. Part 1の生成完了後、Scene EditorでPart 2を選択し、Clipの設定を確認して「プロジェクト保存」します。
3. ComfyUIに戻り、もう一度実行します。同じプロジェクトの場合、プロジェクトのパスを貼り直す必要はありません。
4. すべてのPartが生成できるまで繰り返します。
5. Scene Editorの「全Part結合」欄で「Part動画を取得」を押します。
6. 各Partの候補から今回の完成動画を選択し、「全Partを結合」を押します。

生成中の待ち時間に次Partを設定することもできます。ComfyUIのコンソールに生成対象の `[H3 MV Part] Part 1/2` などのログが表示され、現在のPartの設定が読み込まれたことを確認してから、次Partを選択して編集・保存してください。生成中のPartの範囲や使用中の素材は変更せず、次Partの実行は現在の生成が完了してから行います。

同じ作品のPartは解像度・フレームレート・映像形式を統一してください。結合処理は動画を再生成しません。

元のPart動画は変更されません。Story + Audioを含むPartは、その生成済み動画の完成音声が結合に使用されます。その他のPartには対応する元楽曲の範囲を使用します。

出力例：

```text
ComfyUI/output/video/MiniMax_H3_MusicVideo/MV_001/
├─ Part_001_00001_.mp4
├─ Part_002_00001_.mp4
└─ MV_Merged_00001_.mp4
```

<a name="quality"></a>
## 5. 画質設定と生成のヒント

| 機能 | 内容 | 初回推奨 |
| --- | --- | --- |
| Resolution | 基本生成のアスペクト比と画素数 | 9:16 / 0.20MP（初期設定） |
| Latent Upscale + Pass2 | 潜在空間で拡大し、2回目の生成で精細化 | OFF |
| Face Refine | 人物の顔を補正 | OFF |
| RTX VSR | NVIDIA RTX GPUを使用した映像の拡大 | OFF |

初回はOFFの状態で映像・楽曲同期の確認を優先してください。その後、必要な画質向上機能を個別にONにして比較します。機能を追加すると生成時間とメモリ使用量が増えます。VRAM不足の場合は解像度を下げ、画質向上機能をOFFにしてください。

既定の画質補正パラメーターはLatent Upscale 1.35倍、Pass2 2 Steps / Denoise 0.18、Face Refine 4 Steps / Denoise 0.25、RTX VSR 1.205倍です。使用モデルや映像内容に応じて調整してください。Block Sparse Attentionなどの内部設定は通常変更不要です。

<a name="project"></a>
## 6. プロジェクトの保存と管理

以下の `ComfyUI/` は使用中のComfyUI本体のフォルダーを指します。Stability Matrixの場合は通常 `Data/Packages/ComfyUI/` です（実際のパッケージ名に読み替え）。プロジェクトや素材は共有モデルフォルダーではなく、ComfyUIのinput/outputに保存されます。出力フォルダーの共有設定を使用している場合は、実際の保存先をご確認ください。

| 内容 | 保存先 |
| --- | --- |
| 楽曲素材 | `ComfyUI/input/H3_MV_Assets/audio/` |
| 参照画像 | `ComfyUI/input/H3_MV_Assets/images/` |
| プロジェクト設定 | `ComfyUI/input/H3_MV_Projects/プロジェクト名/mv_project.json` |
| 生成動画 | `ComfyUI/output/video/MiniMax_H3_MusicVideo/プロジェクト名/` |

- 「プロジェクト保存」で現在の編集内容を保存し、「読込」で再開できます。
- 「設定をJSON保存」で設定のバックアップを別途保存できます。楽曲や画像ファイルそのもの、生成済み動画、ComfyUI側の解像度・LoRA等の設定は含まれません。
- 素材を移動・削除すると、以前のプロジェクトが参照できなくなることがあります。
- 同じPartを再生成すると連番が増えます。結合時はファイルの番号・内容を確認し、現在の作品に対応する動画を選んでください。
- 楽曲ごとに別のプロジェクト名を使用することを推奨します。

<a name="troubleshooting"></a>
## 7. 困ったとき

| 症状 | 確認すること |
| --- | --- |
| Scene Editorが開かない | ComfyUIの起動状態、ポート番号、Scene Editorの配置先、起動ログのImport Failed。再起動後Ctrl+F5 |
| ワークフローにMissing Nodesと出る | 「必須カスタムノード」を確認して不足分を導入 |
| モデルが選択できない | ファイル名と配置フォルダー、共有モデルパス、ComfyUIの再起動 |
| プロジェクトを読み込めない | Scene Editorで保存し、画面下部でコピーした正しい相対パスを指定したか |
| 生成開始時にエラー | 楽曲・プロンプト・参照画像・Clip尺・Final Fitの条件を確認 |
| 目的のPartが生成されない | Scene Editorで対象Partを選択後に「プロジェクト保存」を押したか |
| VRAMが不足する | 解像度を下げ、Latent Upscale・Face Refine・RTX VSRをOFFにして再検証 |
| 全Partを結合できない | すべてのPartの生成・保存、候補動画選択、統一された映像形式・尺を確認。FFmpegが見つからないエラーの場合のみ、使用中のComfyUI環境でFFmpegまたは `imageio-ffmpeg` の利用可否を確認 |
| Story + Audioに意図しない音楽が混ざる | プロンプトで必要な音声のみを明示。元楽曲音量と生成音声音量は別設定。生成音声内部のBGMだけを自動除去する機能はない |

H3の生成結果には揺らぎがあり、すべてのプロンプト、音声、動作が意図どおりになるとは限りません。短いClip・低い解像度から確認し、必要に応じて再生成してください。
