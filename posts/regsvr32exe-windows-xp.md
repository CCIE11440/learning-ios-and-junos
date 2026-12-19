---
title: "regsvr32.exe 使用技巧解決你的Windows XP頭痛問題"
date: 2007-08-03
original_url: https://ccie11440.blogspot.com/2007/08/regsvr32exe-windows-xp.html
source: https://ccie11440.blogspot.com/
---

資料來源: 中关村网友社区 <http://www.newzgc.com/bbs/>  
  
有時候彈出應用程式:........- 應用程式錯誤: "0x......." 指令引用的 "0x........" 記憶體。該記憶體不能為 "written"或read 也可以在運行中輸入CMD 在用命令:for %1 in (%windir%\system32\\*.dll) do regsvr32.exe /s %1註冊下所有的dll.也許可以幫你解決問題.Windows XP的“體重”比起其它系統，已經成為一個不折不扣的“大胖子”。各優化“瘦身”技巧早已佈滿各大IT報刊雜誌，望著Windows XP的“Windows”成百上千的DLL（動態連結程式庫）檔，為使系統更清爽，我們可以通過regsvr32.exe程式重新註冊修復和反註冊遮罩系統功能，以減少系統資源。很多朋友都用過Windows系統下提供的regsvr32.exe這個命令。不要瞧不起這個小命令。有時候它可能幫你解決大問題。  
  
一、輕鬆修復IE流覽器  
很多經常上網的朋友都有過這樣的經歷：IE不能打開任何新的視窗，。用滑鼠點擊超聯接也沒有任何的反應。這是一般情況下需要重新開機機器或者重新安裝IE就能解決問題。其實根本沒這麼 麻煩，使用regsvr32.exe命令就可以輕鬆搞定。在開始---運行裡輸入“regsvr32.exe actxprxy.dll”回車 確定；再次輸入運行Regsvr32.exe shdocvw.dll”回車。重新開機電腦後IE被輕鬆修復。上網一切正常如初。  
  
二、解決windows無法線上升級的問題  
windows漏洞很多。每隔一段時間都需要使用windows update來升級自己的系統。可這個程式總是出現無法使用的情況。這個時候使用regsvr32.exe有可以幫助我們解決這個問題。開始---運行--輸入regsvr32.exe wupdinfo.dll回車。這是系統重新註冊了UPDATE的元件。重新開機機器後有可以升級你的系統。  
  
三、卸載 WIN XP中的雞肋功能  
XP系統中有的服務不僅佔用系統資源嚴重，而且功能要強不強，要弱不弱。根本不如一些專業的軟體來的方便。比如它的圖片予覽功能和ZIP壓縮功能。這個時候我們就可以使用regsvr32.exe工具來卸載掉這些雞肋。開始--運行---輸入regsvr32.exe /u zipfldr.dll就可以卸載掉功能。如以後需要這個功能，只需要再次輸入regsvr32 zipfldr.dll即可。同樣，開始-運行---輸入regsvr32.exe /u thumbvw.dll就可以卸載掉圖片予覽功能。需要恢復時輸入regsvr32 thunbvw.dll  
  
四、防範網路腳本病毒有新招  
網路腳本病毒會在你流覽網頁的同時不知不覺的被感染。這種病毒有時候一般的殺毒軟體根本查不到。其實這種病毒很多情況下都是調用了FSO物件（file system object檔案系統物件）。因此我們只需要禁止FSO就可以有效的防止這種病毒的傳播。操作的方法也很簡單。開始-運行--輸入“regsvr32.exe /u scrrun.dll就可以禁用FSO。需要時輸入regsvr32.exe scrrun.dll即可。  
  
相信很多朋友看見上面的介紹多少對regsvr32.exe都有了一些瞭解。其實這個命令是windows中控制項檔（副檔名為.dll ，.ocx，.cpl）的註冊和反註冊工具。這個命令在WIN98下的位置在/WINDOWS/SYSTEM中。其實一般情況下，所謂的註冊的意義就是把一些控制項檔放在它應該在的位置上（不嚴格的說）。而有一些系統的控制項或者其它情況下用這個命令就方便的多。關於這個命令的參數，請大家參考此貼的第一個圖。一般情況下只用到/U這個參數。  
  
　　regsvr32.exe使用詳解：regsvr32.exe是32位元系統下使用的DLL註冊和反註冊工具，使用它必須通過命令列的方式使用，格式是：  
　　regsvr32 [/u] [/s] [/n] [/i][:cmdline]] DLL檔案名  
　　命令可以在“開始→運行”的文字方塊中，也可以事先在bat批次處理文檔中編寫好命令。未帶任何參數是註冊DLL文件功能，其它參數對應功能如下：  
　　/u：反註冊DLL檔；  
　　/s：安靜模式（Silent）執行命令，即在成功註冊/反註冊DLL檔前提下不顯示結果提示框。  
　　/c：控制埠；  
　　/i：在使用/u反註冊時調用DllInstall；  
　　/n：不調用DllRegisterServer，必須與/i連用。  
　　單獨運行regsvr32.exe程式，可以看到彈出一“No DLL name specified”的錯誤提示框，並且可以看到參數原英文提示資訊。  
　輸入DLL檔案名時，如果待處理的是非系統檔，必須在檔案名前添加檔絕對路徑，必須注意的是檔路徑不包含中文，否則很可能導致處理失敗。如果碰到regsvr32不能正常執行時，很可能系統檔遭到破壞，因為使用regsvr32.exe時會調用到 Kernel32.dll、User32.dll和Ole32.dll三個檔，在DOS模式或其它系統替換正常檔即可解決.  
  
五、遮罩對壓縮檔的支持  
　　早在Windows千禧版（Me）時，微軟就在系統內置了對ZIP檔的支持，不過微軟似乎並不關心其功能，以至於在Windows Server 2003的ZIP功能也僅僅停留在把ZIP檔當成資料夾流覽、壓縮等支援。主流壓縮軟體WinRAR已經遍佈天下，Windows自帶的ZIP流覽自然有理由丟之門外。　　點擊“開始→運行”，在運行輸入框中輸入“regsvr32 /u zipfldr.dll”(不包括引號，下同)，回車即可。同樣，如果不喜歡系統查看CAB壓縮包，輸入“regsvr32 /u cabview.dll”來取消對cabview.dll的註冊。 系統內置了對ZIP檔的支援  
  
六、遮罩視頻預覽和燒錄功能  
　　每當用資源管理器選中一個視頻檔時，XP會在左側面板預覽顯示，不過這對於較大的視頻檔時，往往要讀上半天。使用者在大多數情況下並不需要預覽，禁止的方法也非常簡單，在運行輸入框中輸入“regsvr32 /u shmedia.dll”即可撤銷視頻預覽。 選中一個視頻檔時，XP會在左側面板預覽顯示  
  
七、遮罩Windows圖片和傳真檢視器  
　　預設情況下，Windows XP預設的圖片查看工具是“Windows圖片和傳真檢視器”，雖然通過安裝ACDSee等其它看圖軟體可以繞開圖片檢視器，但未真正“消滅”此工具。在運行輸入框中輸入“regsvr32 /u shimgvw.dll”，回車即可棄圖片檢視器於系統外。 安裝ACDSee等其它看圖軟體可以繞開圖片檢視器但未真正“消滅”此工具  
  
八、拯救失落的“搜索”  
　　不知是與軟體的衝突還是優化錯誤，最近一些朋友的Windows XP的搜索介面空白無物，昔日的搜索助手已“不見蹤影”，右視窗仍然有檔清單方塊，使用其它系統功能正常。何故？　　可以肯定，系統的搜索功能檔出錯，後來知道是urlmon.dll此程式庫註冊不正常，解決方法也相當簡單：在運行輸入框中輸入“regsvr32 urlmon.dll”，回車後，重新運行搜索視窗，即可恢復。 系統的搜索功能檔出錯  
  
九、糾正IE保存mht網頁錯誤  
　　點擊Internet Explorer“文件→另存為”命令功能表，在“保存類型”中選擇“Web電子郵件檔案(.mht)”格式後保存檔錯誤。 在“保存類型”中選擇“Web電子郵件檔案(.mht)”格式後保存檔錯誤 　　在運行輸入框中輸入“regsvr32 inetcomm.dll”，回車即可解決。　　如果在使用 OE時提示“無法啟動Outlook Express。應用程式無法創建字體緩存物件。電腦內容不足或磁片已滿。請與Microsoft支持部門聯繫以獲取更多的幫助。 (0x8007000E，14000)”，點擊“確定”後又彈出“MSOE.dll無法初始化，Outlook Express無法啟動。Outlook Express可能沒有正確安裝。”的提示框，從提示的資訊似乎是系統磁碟空間滿，其實這也是“inetcomm.dll”沒有正確連結導致，通過同樣方法解決。 使用 OE時提示無法啟動Outlook Express。  
  
十、在使用Windows Update更新操作時，提示“IEXPLORE錯誤”，無法繼續更新操作。　　首先在運行輸入框中輸入“regsvr32 /u wuv3is.dll”反註冊此程式庫，接著進入“X:\Program Files\Windows Update”（X為Windows XP的在盤符），刪除wuv3is.dll文件。最後重新執行Windows Update操作，系統會重新生成wuv3is.dll檔，錯誤提示也不會再彈出

CCIE#11440 (R&S, SP)
CCSI#31346
