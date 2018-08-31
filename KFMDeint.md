# KFMDeint

KFMを使ったインタレース解除。

mode=3で使うと24p,30p,60pの3クリップを返す。（正確には、引数にfpsを渡すと該当クリップを返す関数を返す。）

```
LWLibavVideoSource("ソースパス").OnCPU(2)
c = KFMDeint(mode=3, cuda=true)
c(24) # 24fpsクリップ
c(30) # 30fpsクリップ
c(60) # 60fpsクリップ
```
