#Separate app into visual and hearing app
以WEARABLEAPPLICATION_VISUAL為例

1. 清除wearableapplication_visual專案內容
2. 複製完整wearableapplication進去
3. 用Android Studio 打開wearableapplication_visual
4. 將build.gradle中的applicationId改為tw.edu.ntust.jojllman.wearableapplication_visual
5. string.xml的 app_name改為視障輔助
6. 若有編碼問題，改為其他編碼再轉回來即可 (文件空白處右鍵 > File Encoding > UTF-16 > convert --> UTF-8 > convert)
7. ChooseClassActivity 中的 mAutoEnter 改成 1，wearableapplication_hearing 的改成2