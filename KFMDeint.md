KFMDeint([KFMDeint.avsi](https://github.com/nekopanda/AviSynthCUDAFilters/blob/master/TestScripts/KFMDeint.avsi))はKFMとKTGMCを使ったインターレース解除フィルタ。内部で[逆テレシネ](https://github.com/nekopanda/AviSynthCUDAFilters/wiki/Inverse-Telecine-Filters)、[QTGMCの補間](https://github.com/nekopanda/AviSynthCUDAFilters/wiki/QTGMC-Supplemental-Filter)、[シーンチェンジ周辺のフレーム置き換え(DecombUCF)](https://github.com/nekopanda/AviSynthCUDAFilters/wiki/DecombUCF)、KTGMC、KSMDegrainを呼んでいる。

### KFMDeint(clip src, int "mode", int "pass", string "preset", float "thswitch", bool "ucf", bool "nr", bool "svp", string "filepath", bool "cuda", int "dev", int "threads", bool "show")

* clip src
  * ソースクリップ（インターレース）
* int mode = 0
  * 処理モード。以下の値が使用可能
    * 0: VFR
    * 1: QTGMCによる60fps
    * 2: KFMによる24fps
    * 3: 24/30/60fpsの3クリップモード
    * 4: VFR(60fps出力)
  * mode=3は、24p,30p,60pの3クリップを返す。（正確には、引数にfpsを渡すと該当クリップを返す関数を返す。）

#### mode=3の例
```
LWLibavVideoSource("ソースパス").OnCPU(2)
c = KFMDeint(mode=3, cuda=true)
c(24) # 24fpsクリップ
c(30) # 30fpsクリップ
c(60) # 60fpsクリップ
```
