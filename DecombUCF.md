KFM(KFM.dll)のシーンチェンジ周辺のフレーム置き換えフィルタ

## KNoiseClip(clip, clip, int "nmin_y", int "range_y", int "nmin_uv", int "range_uv")
DecombUCF用ノイズ解析前処理フィルタ
* clip
  * ソースクリップ
* clip
  * ノイズ検出用クリップ（ソースクリップにガウシアンフィルタ等を掛けたクリップ）
* int nmin_y = 1
* int range_y = 128
* int nmin_uv = 1
* int range_uv = 128

## KAnalyzeNoise(clip, clip, clip "pad")
DecombUCF用ノイズ解析フィルタ
* CUDA対応: Yes
* clip
  * ソースクリップ
* clip
  * KNoiseClipクリップ
* clip "pad"
  * KFMPadクリップ


## KDecombUCFParam(int "chroma", float "fd_thresh", int "th_mode", float "off_t", float "off_b", float "namax_thresh", float "namax_diff", float "nrt1y", float "nrt2y", float "nrt2x", float "nrw", bool "show", float "y1", float "y2", float "y3", float "y4", float "y5", float "x1", float "x2", float "x3", float "x4", float "x5")
DecombUCFのパラメータクリップ
* CUDA対応: -
* int chroma = 1
  * [0-2] #(0:Y),(1:UV),(2:YUV) for noise detection
* float fd_thresh = 128
  * [0-] #threshold of FieldDiff #fd_thresh = FieldDiff * 100 / (Width * Height)
* int th_mode = 0
  * [1-2:debug][3-7:normal][8-10:restricted] #preset of diff threshold. you can also specify threshold by x1-x5 y1-y5(need th_mode=0).
* float off_t = 0
  * offset for diff threshold of top field (first field, top,diff<0)
* float off_b = 0
  * offset for diff threshold of bottom field (second field, botom, 0<diff)

* reverse (chroma=0のみで機能。ノイズ量の絶対値が多過ぎる場合、映像効果と考えノイズの大きいフィールドを残す(小さいほうはブロックノイズによる平坦化))
  * int namax_thresh = 82
    * 82 #MX:90 #[0-256] #disabled with chroma=1 #upper limit of max noise for Noise detaction (75-80-83)
  * int namax_diff = 38
    * 30-40 #disabled with chroma=1  #If average noise >= namax_thresh,  use namax_diff as diff threshold.

* NR
  * float nrt1y  = 28
    * 28-29-30 #threshold for nr
  * float nrt2y = 36
    * 36-36.5-37 #exclusion range
  * float nrt2x = 53.5
    * 53-54-55 #exclusion range
  * float nrw = 2
    * 1-2 #diff weight for nr threshold

* bool show = false
  * デバッグ用表示をオンにする（実際の挙動は各フィルタによって異なる）
* float y1, y2, y3, y4, y5, x1, x2, x3, x4, x5
  * スコア計算パラメータ

## KDecombUCF(clip, clip, clip, clip, clip, clip)
24pクリップを分析して24pクリップに適用するフィルタ（オリジナルと同等）
* CUDA対応: Yes
* clip
  * 適用対象24pクリップ
* clip
  * KDecombUCFParamクリップ
* clip
  * 

例
```
srcpath = "..."
src = LWLibavVideoSource(srcpath,dominance=1,repeat=True).OnCPU(2)
bob = src.KTGMC(Preset="Faster")
before = src.KTGMC(Preset="Faster", PrevGlobals="Reuse", useFlag=1)
after = src.KTGMC(Preset="Faster", PrevGlobals="Reuse", useFlag=2)
fields = src.SeparateFields().Crop(4,4,-4,-4).Align()
noise = fields.KGaussResize(p=2.5)
noise = src.KAnalyzeNoise(fields.KNoiseClip(noise), src.KFMSuper()).OnCUDA(2)
param = KDecombUCFParam()
bob.KDecombUCF60(param, noise, before, after).OnCUDA(2)
```