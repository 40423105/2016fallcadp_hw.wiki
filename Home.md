9/22筆記
網址:http://chiamingyen.github.io/kmolab/blog/index.html
下載網址:140.130.17.17(只能在學校裡使用) 2016fall裡的檔案倒數兩個擇一下載(ana2016fall_os(3.0g)or mini2016fall.7z(98m))
1.創2016fallcadp_hw 將README打勾 格式:python 加密:agpl 
  新增gh-pages分支 進入setting 點branches 將master變更為gh-pages 點update
2.git clone 2016fallcadp_hw  
  cd 2016fallcadp_hw
  git branch
  git checkout gh-pages
  git branch(再次檢查)
3.創 學號.github.io  將README打勾 格式:python 加密:agpl
  點選create new file 
  打入index.html
  點commit new file
4.創 2016fallcadp_ag100(組別)  將README打勾 格式:python 加密:agpl
  將2016fallcadp_ag100 clone下來
  cd 2016fallcadp_ag100
  git branch
  git checkout gh-pages
  git branch(再次檢查)
  將自己的2016fallcadp_hw clone網址複製
  git submodule add -b gh-pages 網址 學號
  git staus(檢查)
  依序將隊友的資料夾加入
  git add -A
  git commit -m "名稱"
  git push origin gh-pages
  完成 
   