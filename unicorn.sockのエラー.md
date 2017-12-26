vagrant ssh接続後、  
unicornを起動すると、ファイルが作成されないエラー。  
unicorn起動する時の動作を要確認。

## 対処
仮想マシンだとローカルの「unicorn.sock」が対応しないみたい。  
マシンの設定箇所で「unicorn.sock」を作成できるようにして対処。  

**config/unicorn.rb**  
`listen "/tmp/unicorn.sock", :backlog => 64`
