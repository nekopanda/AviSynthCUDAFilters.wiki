KFM(KFM.dll)は、Amatsukaze用に実装したフィルタ郡。以下の機能のフィルタがある。

* QTGMCの補間
* 60p出力を前提とした24p処理
* 時間軸平均化、バンディング低減、エッジ強調などの画質調整

以下、各フィルタのドキュメント

## KAnalyzeStatic(clip, float "thcombe", float "thdiff")
QTGMCの出力にstatic部分をマージするための解析フィルタ。アルゴリズム的には、コーミング判定されたピクセル、かつ、動かないピクセルをマージする。
* CUDA対応: Yes
* clip
  * QTGMCの元となったソースクリップを渡す
* int thcombe = 30
  * コーミング判定しきい値。この値を小さくすると、より広範囲をコーミングありとするようになる。
* int thdiff = 15
  * 動かない判定しきい値。この値を大きくすると、より広範囲を動いていないと判定するようになる。

## KShowStatic(clip, clip)
KAnalyzeStaticの解析結果を可視化するフィルタ。
* CUDA対応: No
* clip
  * KAnalyzeStaticクリップ
* clip
  * ソースクリップ

## KMergeStatic(clip, clip, clip)
KAnalyzeStaticの結果を元に、QTGMCの出力とソースをマージするフィルタ
* CUDA対応: Yes
* clip
  * QTGMCの出力クリップ
* clip
  * ソースクリップ（QTGMCクリップの半分のフレームレートであること前提）
* clip
  * KAnalyzeStaticクリップ

## KFMFrameAnalyze(clip, int "threshMY", int "threshSY", int "threshMC", int "threshSC")
フレームごとのフィールドマッチング値を計算
* CUDA対応: Yes
* clip
  * マッチングを計算するソースクリップ
* int threshMY = 15
  * Y成分の動きしきい値
* int threshSY = 7
  * Y成分の縞しきい値
* int threshMC = 20
  * Chroma成分の動きしきい値
* int threshSC = 8
  * Chroma成分の縞しきい値

## KFMFrameAnalyzeShow(clip, int "threshMY", int "threshSY", int "threshMC", int "threshSC")
KFMFrameAnalyzeの可視化デバッグ用フィルタ。計算はKFMFrameAnalyzeと同じだが、可視化されたクリップを出力する。
* CUDA対応: No
* 引数はKFMFrameAnalyzeと同じなので説明は省略

## KFMFrameAnalyzeCheck(clip, clip)
KFMFrameAnalyzeデバッグ用フィルタ。２つのKFMFrameAnalyzeの結果が一致することチェックする。
* CUDA対応: No
* clip
  * KFMFrameAnalyzeクリップA
* clip
  * KFMFrameAnalyzeクリップB
		
## KFMCycleAnalyze(clip, clip, float "lscale", float "costth")
KFMFrameAnalyzeの結果から、プルダウンパターンをサイクルごとに判定
* CUDA対応: ***No***
* clip
  * KFMFrameAnalyzeクリップ
* clip
  * ソースクリップ
* float lscale = 5.0
  * 大きい縞（KFMFrameAnalyzeで縞しきい値の3倍以上ある縞）を加味するときの係数。大きいほど「大きい縞」を重要視する。
* float costth = 1.0
  * 24p判定コスト閾値。大きいと判定が厳しくなり、コストの数値が大きくなる

## KTelecine(clip, clip, bool "show")
KFMCycleAnalyzeの結果から、ソースクリップをテレシネ変換する。
* CUDA対応: Yes
* clip
  * ソースクリップ
* clip
  * KFMCycleAnalyzeクリップ
* bool show = false
  * 左上に判定結果を表示（CUDA非対応）

## KRemoveCombe(clip, float "thsmooth", float "smooth", bool "uv", bool "show", float "thcombe")
しきい値以下のコーミング部分をフレーム内だけでコーミング除去し、しきい値を超えるコーミング部分は、何もせずにその位置を出力するフィルタ。小さいコーミングはフレーム内で除去し、大きいコーミングは、よりアグレッシブにインタレ解除されたクリップからマージするという使い方を想定。しきい値を大きくすれば、コーミングをブレンドにより完全に除去することもできる。コーミング残存判定結果は8x8ピクセルのブロックごとに、コーミング値が出力される。
* CUDA対応: Yes
* clip
  * 入力クリップ
* float thsmooth = 30
  * コーミング判定しきい値。この値が小さいと、より広範囲をコーミングありと判定し、除去を試みる。
* float smooth = 100
  * コーミング除去する限界値。上下ピクセルとの色の差がこれを超えるピクセルはコーミング除去せずに残す。
* bool uv = false
  * コーミング判定にクロマ成分も見るかどうか
* bool show = false
  * コーミング残存判定結果で、コーミング値がthcombe以上のピクセルを表示する。（CUDA非対応）
* float thcombe = 100
  * show用のしきい値
		
## KShowCombe(clip)
KRemoveCombeで出力されたコーミングブロックを表示する
* CUDA対応: No
* clip
  * KRemoveCombeクリップ
	
## KRemoveCombeCheck(clip, clip)
KRemoveCombeデバッグ用フィルタ。２つのKRemoveCombeの結果が一致することチェックする。
* CUDA対応: No
* clip
  * KRemoveCombeクリップA
* clip
  * KRemoveCombeクリップB
		
## KFMSwitch(clip, clip, clip, clip, float "thresh", bool "show")
60pフレームと24pフレームを切り替える。出力は60p固定。
* CUDA対応: Yes
* clip
  * 60pクリップ
* clip
  * 24pクリップ
* clip
  * KFMCycleAnalyzeクリップ
* clip
  * KRemoveCombeクリップ
* float thswitch = 0.8
  * 60pと24pを切り替えるしきい値。KFMCycleAnalyzeが出力する24pコスト（大きいほど24pでない可能性が高い）を元に、しきい値を超えるサイクルは60pフレーム、しきい値以下のサイクルは24pフレームを出力する。
* float thpatch = 40
  * 24p判定されたフレームで、KRemoveCombeクリップの残存コーミング値がこの値以上のピクセルは、60pフレームから取得される。
* bool show = false
  * 判定結果を左上に表示する（CUDA非対応）
* bool showflag = false
  * 24p判定されたフレームで、60pフレームから取得される部分を青く表示する。

## KTemporalNR(clip, int "dist", float "thresh")
時間軸平均化フィルタ
* CUDA対応: Yes
* clip
  * ソースクリップ
* int dist = 3
  * 最大参照フレーム距離。参照フレーム数はソースフレームも含めてdist * 2  + 1枚。
* float thresh = 1※
  * 平均化対象画素しきい値。1にするとソース画素と±1の画素のみを加算して平均化する

## KDeband(clip, int "range", float "thresh", int "sample", bool "blur_first")
AviUtlのバンディング低減フィルタを移植
* CUDA対応: Yes
* clip
  * ソースクリップ
* int range = 25
  * オリジナルのrangeに相当
* float thresh = 1※
  * オリジナルのY,Cb,Crに相当。Y,Cb,Crで同じ値しか設定できない。値は、オリジナルのスケールは適用されず、8bit画素値でのしきい値で指定する。8bitソースに対しては1を設定すればだいたいOK
* int sample = 1
  * オリジナルのsampleに相当
* bool blur_first = false
  * オリジナルの「ブラー処理を先に」に相当

## KEdgeLevel(clip, int "str", float "thrs", int "repair", bool "uv", bool "show")
AviUtlのエッジレベル調整を移植
* CUDA対応: Yes
* clip
  * ソースクリップ
* int str = 10
  * オリジナルの「特性」に相当
* float thrs = 10※
  * オリジナルの「閾値」に相当。ただし、スケールは8bit画素値でのしきい値となっているので、オリジナルの25はだいたい10に相当。
* int repair = 0
  * 0でオリジナルと同等の処理。>0で新アルゴリズム処理。
  * 新アルゴリズム: "(repair + 1) / 2" 回エッジレベル調整フィルタを掛けて、repair 回Repair(mode=3)相当の処理で適用する。エッジレベル調整は、対象ピクセルから甘いエッジのみ適用するよう修正されたアルゴリズムが適用される。
* bool uv = false
  * falseでオリジナルと同等。trueでchroma成分も処理。
* bool show = false
  * エッジ判定を出力。repair>0の場合は、"(repair + 1) / 2" 回のうち、最後のフィルタ適用で判定されたエッジが出力される。（CUDA非対応）

※8bit基準の値を入れると高ビットでも自動スケールするようになっている。floatなので小数点以下も有効であることに注意。
