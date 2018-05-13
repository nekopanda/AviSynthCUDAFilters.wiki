KFM(KFM.dll)のQTGMC補間フィルタ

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
