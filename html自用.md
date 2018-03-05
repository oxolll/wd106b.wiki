# 基本元素架構  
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
1.<code> -> 計算機代碼

2.<kbd> -> 鍵盤碼

3.<samp> -> 計算機代碼樣本

4.<var> -> 變量

5.<pre> -> 區內可用空格
```
# 屬性
## 屬性-Informaton
```
屬性總是以 名稱/值 型式出現 , 即 name="value"  
屬性值應該被包在引號內 , 雙引號最常使用 , 單引號也可使用  
屬性和屬性值對大小寫不敏感
```