W1、W2：

機械設計工程課程倉儲 https://github.com/mdecourse

創造力=自學能力(英文+知識)+程式能力(邏輯+數學)+想像力(勇於挑戰)

來學校原因：1.學習團隊 2.網路上資料太多

Fork 到機械設計課程倉儲
 
  Fork定義：為一種特殊連結，下層可提交改版內容，由上層同意才可正式改版，達到共同維護倉儲的效果

建立自己的倉儲，以"s"加學號建立=s40523239========個人倉儲：https://github.com/s40523239

建立個人網頁，以"s"+學號.github.io：https://s40523239.github.io/

試著研究html

html img =>圖片

html a href=>連結

W3：

課程導引網誌: http://chiamingyen.github.io/kmolab/blog/tag/2016fallcp.html

程式能力：工具、特定格式
口語、文字、2D、3D、理論分析、實作=>表達程式能力
程式學習順序：Python3==>javascript==>C==>C++==>java
利用"ShareX"錄下練習影片，並上傳至Vimeo或youtube

錄影工具教學網址：http://chiamingyen.github.io/kmolab/blog/dian-nao-cao-zuo-liu-cheng-lu-ying-gong-ju.html

教學影片網址：https://vimeo.com/user24079973

Brython Server(伺服器上可以測試程式)(http://8888.kmol.info/)

Python3程式庫：https://github.com/mdecourse/2016fallcp/blob/master/Python3Programs.txt

W4：

網路太慢?==>瀏覽器=>設定=>顯示進階設定=>變更proxy設定=>LAN設定=>proxy伺服器打勾=>位址：proxy.mde.tw，連接埠：3128

W5：

國慶日放假

W6：

開mini2016fall=>start.bat=>git clone + 網址= 把網址上的東西載下來到近端(電腦裡)

git branch=分支

cd+名稱=更換目錄

mkdir+名稱=建立子目錄

LEO：

ctrl
    
    +u=向上移動

    +d=向下移動

    +r=向右移動

    +l=向左移動

    +i=新增內容

W7：

data3 = open("w6_group.txt").read()

print(data3)

group = data3.splitlines()

1#print(len(group))

result_g = []

registered = []

for line in group:
  #去除每一行最後的空白成員

sline = line.split(",")

#print(sline )

#再將各組切成個別成員

for m in sline:

    result_g.append(m)

print(result_g)

registered = data.splitlines()[:-1]

W10：

Leo Editor功用:一種用Python寫的程式編輯器，可用樹狀架構處理資料(樹狀架構:可以有從屬的功用，分門別列)

@edit與button用法

ctrl+b用法

try:except:用法

網誌功用:可以記錄內容，並提供關鍵字keyword(Web blog,category,tag,search,date,pelican markdown html)收尋，依照時間、類別管理等相關功用

Web blog = Weblog(www->browser)





















@language md
Title: w10
Date: 2016-11-14 12:00
Category: Misc
Tags: 使用導引, 創造力, 表達能力, 協同設計
Author: yen

Brython 繪圖

<!-- PELICAN_END_SUMMARY -->

繪圖流程,導入資料庫,啟動,然後引用各種模組開始繪圖

<!-- 導入 Brython 標準程式庫 -->
<script type="text/javascript" 
    src="https://cdn.rawgit.com/brython-dev/brython/master/www/src/brython_dist.js">
</script>

<!-- 啟動 Brython -->
<script>
window.onload=function(){
brython(1);
}
</script>

<!-- 以下實際利用  Brython 畫一條直線 -->
<canvas id="japanflag1" width="600" height="250"></canvas>
<script type="text/python3">
from browser import document as doc
import math
# 準備繪圖畫布
canvas = doc["japanflag1"]
ctx = canvas.getContext("2d")
 
# 以下可以利用 ctx 物件進行畫圖
# 先畫一條直線
ctx.beginPath()
# 設定線的寬度為 1 個單位
ctx.lineWidth = 1
# 將畫筆移動到 (100, 100) 座標點
ctx.moveTo(0, 0)
# 然後畫直線到 (150, 200) 座標點
ctx.lineTo(0, 200)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(30, 0)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(30, 200)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(60, 0)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(60, 200)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(90, 0)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(90, 200)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(120, 0)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(120, 200)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(150, 0)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(150, 200)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(0, 0)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(150, 0)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(0, 50)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(150, 50)
# 將畫筆移動到 (0, 100) 座標點
ctx.moveTo(0, 100)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(150, 100)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(0, 150)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(150, 150)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(0, 200)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(150, 200)
# 設定顏色為藍色, 也可以使用 "rgb(0, 0, 255)" 字串設定顏色值
ctx.strokeStyle = "blue"
# 實際執行畫線
ctx.stroke()
ctx.closePath()
</script>

<canvas id="japanflag3" width="600" height="300"></canvas>
<div id="container3"></div>
<script type="text/python3">
from browser import document as doc
from browser import html
import math
import re
# 準備繪圖畫布
canvas = doc["japanflag3"]
container = doc["container3"]
ctx = canvas.getContext("2d")
# 以下可以利用 ctx 物件進行畫圖

# 水平線
for i in range(5):
    ctx.beginPath()
# 設定線的寬度為 1 個單位
    if i == 0:
        ctx.lineWidth = 7
    else:
        ctx.lineWidth = 1
    ctx.moveTo(99, 100+i*30)
    ctx.lineTo(201, 100+i*30)
    # 設定顏色為藍色, 也可以使用 "rgb(0, 0, 255)" 字串設定顏色值
    ctx.strokeStyle = "blue"
    ctx.stroke()
    ctx.closePath()

# 垂直線
for i in range(6):
    ctx.beginPath()
# 設定線的寬度為 1 個單位
    ctx.lineWidth = 1
    ctx.moveTo(100+i*20, 100)
    ctx.lineTo(100+i*20, 220)
    # 設定顏色為藍色, 也可以使用 "rgb(0, 0, 255)" 字串設定顏色值
    ctx.strokeStyle = "blue"
    ctx.stroke()
    ctx.closePath()

# 1 與 A7
ctx.beginPath()
ctx.fillStyle = 'black'
ctx.strokeStyle = "black"
ctx.font = "30px Arial"
ctx.fillText("A Major", 105, 70)
ctx.arc(140, 145, 9, 0, 2*math.pi, False)
ctx.fill()
ctx.stroke()
ctx.closePath()

ctx.beginPath()
ctx.fillStyle = 'white'
ctx.font = "16px Arial"
ctx.fillText("1", 135, 150)
ctx.fill()
ctx.stroke()
ctx.closePath()


# 2
ctx.beginPath()
ctx.fillStyle = 'black'
ctx.strokeStyle = "black"
ctx.arc(160, 145, 9, 0, 2*math.pi, False)
ctx.fill()
ctx.stroke()
ctx.closePath()

ctx.beginPath()
ctx.fillStyle = 'white'
ctx.font = "16px Arial"
ctx.fillText("2", 155, 150)
ctx.fill()
ctx.stroke()
ctx.closePath()

# 3
ctx.beginPath()
ctx.fillStyle = 'black'
ctx.strokeStyle = "black"
ctx.arc(180, 145, 9, 0, 2*math.pi, False)
ctx.fill()
ctx.stroke()
ctx.closePath()

ctx.beginPath()
ctx.fillStyle = 'white'
ctx.font = "16px Arial"
ctx.fillText("3", 175, 150)
ctx.fill()
ctx.stroke()
ctx.closePath()

# o
ctx.beginPath()
ctx.arc(120, 85, 7, 0, 2*math.pi, False)
ctx.lineWidth =3
ctx.strokeStyle = "black"
ctx.stroke()
ctx.closePath()

# o
ctx.beginPath()
ctx.arc(200, 85, 7, 0, 2*math.pi, False)
ctx.lineWidth =3
ctx.strokeStyle = "black"
ctx.stroke()
ctx.closePath()

# x
ctx.beginPath()
#ctx.arc(50, 170, 7, 0, 2*math.pi, False)
ctx.moveTo(44, 164)
ctx.lineTo(56, 176)
ctx.moveTo(56, 164)
ctx.lineTo(44, 176)
ctx.lineWidth =3
ctx.strokeStyle = "black"
ctx.stroke()
ctx.closePath()

# 以下將 canvas 畫布內容轉為 img tag, 並且顯示在 container 物件
img = canvas.toDataURL("image/png")
# 利用 re.sub, 將原本要直接開圖檔的 data:image 標頭, 改為 data:application/octet-stream, 可直接下載存檔
# 使用 re 模組之前必須先 import re
img = re.sub("^data:image\/[^;]", "data:application/octet-stream", img)
# 宣告 anchor markup attribute download, 可以指定下載儲存檔名
container <= html.A("save image", href=img, download="guitar_chord.png")
</script>







   