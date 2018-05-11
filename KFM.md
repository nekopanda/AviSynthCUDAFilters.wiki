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

## KFMPad(clip)
解析用にpaddingしたクリップ（KFMSuper等の入力に必要）
* CUDA対応: Yes
* clip
  * ソースクリップ

## KFMSuper(clip, clip)
フィールドマッチング解析クリップ（KPreCycleAnalyze等の入力に必要）
* CUDA対応: Yes
* clip
  * ソースクリップ
* clip
  * ソースクリップをKFMPadしたクリップ

## KPreCycleAnalyze(clip, int "threshMY", int "threshSY", int "threshMC", int "threshSC")
フレームごとのフィールドマッチング値を計算（旧バージョンのKFMFrameAnalyzeに相当するフィルタ）
* CUDA対応: Yes
* clip
  * KFMSuperクリップ
* int threshMY = 20
  * Y成分の動きしきい値
* int threshSY = 12
  * Y成分の縞しきい値
* int threshMC = 24
  * Chroma成分の動きしきい値
* int threshSC = 16
  * Chroma成分の縞しきい値

## KFMSuperShow(clip, int "threshMY", int "threshSY", int "threshMC", int "threshSC")
KFMSuperの可視化デバッグ用フィルタ。計算はKPreCycleAnalyzeと同じだが、可視化されたクリップを出力する。
* CUDA対応: No
* 引数はKPreCycleAnalyzeと同じなので説明は省略
	
## KFMCycleAnalyze(clip, clip, float "lscale", float "costth", float "adj2224", float "adj30")
KPreCycleAnalyzeの結果から、プルダウンパターンをサイクルごとに判定
* CUDA対応: ***No***
* clip
  * KPreCycleAnalyzeクリップ
* clip
  * ソースクリップ
* float lscale = 5.0
  * 大きい縞（KFMFrameAnalyzeで縞しきい値の3倍以上ある縞）を加味するときの係数。大きいほど「大きい縞」を重要視する。
* float costth = 1.5
  * 24p判定コスト閾値。大きいと判定が厳しくなり、コストの数値が大きくなる
* float adj2224 = 0.5
  * 縞なし24fpsの重み付け（数値を大きくすると縞なし24fpsパターンが選ばれにくくなり、小さいと選ばれやすくなる）
* float adj30 = 0.7
  * 30fpsの重み付け（数値を大きくすると30fpsパターンが選ばれにくくなり、小さいと選ばれやすくなる）

## KTelecine(clip, clip, bool "show")
KFMCycleAnalyzeの結果から、ソースクリップをテレシネ変換する。
* CUDA対応: Yes
* clip
  * ソースクリップ
* clip
  * KFMCycleAnalyzeクリップ
* bool show = false
  * 左上に判定結果を表示

## KTelecineSuper(clip, clip)
KFMCycleAnalyzeの結果から、KFMSuperクリップをテレシネ変換する。
* CUDA対応: Yes
* clip
  * KFMSuperクリップ
* clip
  * KFMCycleAnalyzeクリップ

## KSwitchFlag(clip, float "thY", float "thC")
KTelecineクリップで縞が残った部分をbobクリップから貼り付けるためのフラグを作成
* CUDA対応: Yes
* clip
  * KTelecineSuperクリップ
* float thY = 60
  * Y成分の縞閾値（大きいと縞判定部分が小さくなり、小さいと大きくなる）
* float thC = 80
  * UV成分の縞閾値（大きいと縞判定部分が小さくなり、小さいと大きくなる）

## KContainsCombe(clip)
KSwitchFlagクリップでbobクリップから貼り付ける部分があるかどうかを返すクリップ
* CUDA対応: Yes
* clip
  * KSwitchFlagクリップ

## KCombeMask(clip, clip)
KSwitchFlagをマスク化するフィルタ
* CUDA対応: Yes
* clip
  * ソースクリップ（画面サイズなどの情報だけ取得するのに使う）
* clip
  * KSwitchFlagクリップ

## KRemoveCombe(clip, clip, float "thY", float "thC")
しきい値以上の縞部分をブレンドにより縞除去する
* CUDA対応: Yes
* clip
  * KFMPadした24pクリップ
* clip
  * KTelecineSuperクリップ（縞判定に使う）
* float thY= 6
  * Y成分の縞判定しきい値。この値が小さいと、より広範囲を縞ありと判定し、除去する。
* float thC= 6
  * UV成分の縞判定しきい値。この値が小さいと、より広範囲を縞ありと判定し、除去する。
		
## KPatchCombe(clip, clip, clip, clip, clip)
KTelecineクリップの縞部分をbobクリップに置き換え
* CUDA対応: Yes
* clip
  * 24pクリップ
* clip
  * 60pクリップ
* clip
  * KFMCycleAnalyzeクリップ
* clip
  * KCombeMaskクリップ
* clip
  * KContainsCombeクリップ

## KFMSwitch(clip, clip, clip, clip, clip, clip "ucfclip", float "thresh", bool "show", bool "showflag")
60pフレームと24pフレームを切り替える。出力は60p固定。
* CUDA対応: Yes
* clip
  * 60pクリップ
* clip
  * KFMCycleAnalyzeクリップ
* clip
  * 24pクリップ
* clip
  * 24pのKCombeMaskクリップ
* clip
  * 24pのKContainsCombeクリップ
* clip
  * 30pクリップ
* clip
  * 30pのKCombeMaskクリップ
* clip
  * 30pのKContainsCombeクリップ
* clip
  * KDecombUCF60クリップ
* float thswitch = 3.0
  * 60pと24p/30pを切り替えるしきい値。KFMCycleAnalyzeが出力する24p/30pコスト（大きいほど24p/30pでない可能性が高い）を元に、しきい値を超えるサイクルは60pフレーム、しきい値以下のサイクルは24p/30pフレームを出力する。
* bool show = false
  * 判定結果を左上に表示する（CUDA非対応）
* bool showflag = false
  * 24p/30p判定されたフレームで、60pフレームから取得される部分を青く表示する。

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
