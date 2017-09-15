[Fortranプログラムの最適化](https://jp.xlsoft.com/documents/intel/fwin/ivfGuide/fortr_ch08.pdf)
>ifortが無くても怖くない!

(a) [Subroutine入門](http://www.nag-j.co.jp/fortran/FI_11.html#_11)   /   (b) [Module入門](http://www.nag-j.co.jp/fortran/FI_16.html#_16)
> 可読性の高いコードの作成

[文字列の空白文字を取り除く](https://sites.google.com/site/infoaofd/Home/computer/gengo/fortran/memo/fortran90mojiretsunoatamatoushironokuuhakumojiwotorinozoku)
>ex) 数字の連番ファイルを作りたいとき，書式を三ケタの`i3`で設定すると，1から99の連番ファイル中に空白が入る。

[OpenMP入門](http://www.nag-j.co.jp/openMP/index.htm)
>　OpenMPを用いた並列化。適用箇所の選定は慎重に!

[ifort静的リンク](https://www.xlsoft.com/jp/products/intel/compilers/manual/for_all_os/index.htm#GUID-B39A0488-05DC-44FC-9DAA-BC415326759D.htm)
>ifortの入っている計算機でコンパイル。ifortの入っていない計算機で実行。ifortが無くても怖くない!
>
>`A-machine:~/> ifort -static-intel -o hoge.out hoge.f90`
>
>`B-machine:~/> hoge.out`

[ポインタ](http://www-het.ph.tsukuba.ac.jp/~ishizuka/Link/F90/sec9.html#9.2.)
> メモリの効率的な利用
