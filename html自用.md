# 基本html架構  
```html
<!DOCTYPE html>
<html>

<head>
<meta charset="utf-8"> 
<title>文檔標題</title>
</head>

<body>
<h1>標題</h1>
<p>內容</p>
</body>

</html>
```
# 元素 標籤(tag)
## 元素-Information
```
<X> => 起始標籤(opening tag) , </X> => 閉合標籤(closing tag)  
空元素(empty content) 以opening tag 為開始為結束 --> 即僅有opening tag  
__良好的原則:__ 所有元素都該關閉  
HTML 對標籤大小寫不敏感 即 <X> = <x>  
```
## 基本標籤(Basic tag)
```html
1.標題    <hn> 標題 </hn> n為1~6數值 , n越小 則此標題級數較大

2.段落    <p> 文字 </p> , 自動換行

3.換行    <br>

4.水平線  <hr> 

5.注釋    <!--欲解釋內文-->
```
## 文本格式化(Formatting)
```html
格式: <X> 內容 </X>
1.<b>      -> 粗體字

2.<em>     -> 強調字 ?效果不明顯

3.<i>      -> 斜體字

4.<small>  -> 小號字

5.<strong> -> 加粗字

6.<sub>    -> 下標字

7.<sup>    -> 上標字

8.<ins>    -> 插入字

9.<del>    -> 刪除線
```
## 計算機輸出
```html
格式: <X> 內容 </X>
1.<code> -> 計算機代碼 ?用途不明

2.<kbd> -> 鍵盤碼 ?xv

3.<samp> -> 計算機代碼樣本 ?用途不明

4.<var> -> 變量 ?用途不明

5.<pre> -> 區內可用空格
```
## 引用 ,引文 ,標籤定義   
```html
1.<abbr>       -> 縮寫        |   <abbr title="詳細內文"> 簡略文字 </abbr>

2.<address>    -> 聯繫資料    | <X> 資料 </X>

3.<bdo>        -> 文字方向    | <bdo dir="rtl(右向左) & ltr(左向右)"> 內文 </bdo>

4.<blockquote> -> 長文引用    | <blockquote cite="網址(URL)"> 欲引用內文 </blockquote>

5.<q>          -> 短文引用    | <q cite="網址(URL)"> 欲引用文 </q>

6.<cite>       -> 引用 , 引證 | <cite> 欲引用文 </cite>

7.<dfn>        -> 定義項目    | <dfn> 文字 </dfn>
```
## 鏈結(Link)
```html
1.一般鏈結 | <a href="網址(URL)"> 鏈結文字 </a>

2.圖片鏈結 | <a href="網址(URL)><img src"網址(URL)" alt="替換文本(非必要)"></a>

3.郵件鏈結 | <a href="email address">鏈結名稱</a>

4.頁面鏈結 | 設定 <a id="提示代號">提示內容</a> 然後加上鏈結 <a herf="#提示代號">鏈結文字</a>
```
## 圖片(Image)
```html
圖片插入 ->僅有圖片 , 無鏈結 | <img src="URL" alt="替代文本(非必要)">
```
## 頭部(Head)可用元素
```html
1.<title> -> df瀏覽器工具欄標題 , 收藏頁面後的標題 , 搜尋結果頁的標題 | <X>文檔標題</X>

2.<style> -> df樣式文件引用地址 , 元素內可渲染文檔 | <style type="value">以屬性渲染文檔</style>

3.<meta>  -> df資料僅可用瀏覽器解析 | <meta name="欲df" content="資料"> 
            
             設定n秒更新當前頁面 | <meta http-equiv="refresh" content="n秒">

4.<link>  -> df與外部資源關係 , 通常鍵連到樣式表 | <link rel="value" type="value" href="URL">

5.<script>

6.<nonscript>

7.<base> -> 描述基本的鍵連位置 , 即html默認鏈結 | <base href="URL">
```
## 樣式/區塊(Style/Section)
```html

```
# 屬性
## 屬性-Informaton
```
屬性總是以 名稱/值 型式出現 , 即 name="value"  
屬性值應該被包在引號內 , 雙引號最常使用 , 單引號也可使用  
屬性和屬性值對大小寫不敏感
```