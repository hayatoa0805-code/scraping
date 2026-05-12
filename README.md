概要

指定したWebページから
・書籍名
・価格
を取得し、books.csv として出力します。

使用技術
Python
requests
BeautifulSoup4
pandas

実装内容
requests を使ったWebページ取得
BeautifulSoup によるHTML解析
CSSセレクタを使ったデータ抽出
書籍名と価格データの整形
pandas を使用したCSV出力
取得データ例
書名,価格
Python入門,2800
データ分析の基礎,3200
