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
# 元素標籤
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
# 屬性
## 屬性-Informaton
```
屬性總是以 名稱/值 型式出現 , 即 name="value"  
屬性值應該被包在引號內 , 雙引號最常使用 , 單引號也可使用  
屬性和屬性值對大小寫不敏感
```