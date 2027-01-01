# kirikiroid2lite
[WIP] kirikiroid2 lite version, without most dependencies.    
Adding audio function for Android and Windows since 2025/5/15 and 2024/12/21.     
NOTE: Kirikiroid2lite is a mod about kirikiroid2 and cocos2d-x framework,  
it's **NOT** a fork of kirikiri2 and kirikiriz, so it may be not what you want.  
It is just for hacking code. You had better use krkrsdl2 or other implementations instead: https://github.com/krkrsdl2/krkrsdl2   
```
  予谓菊，花之隐逸者也；  
  牡丹，花之富贵者也；  
  莲，花之君子者也。  
  噫！菊之爱，陶后鲜有闻。  
  莲之爱，同予者何人？  
  牡丹之爱，宜乎众矣！  
  ——周敦颐《爱莲说》    
```
```
  我自横刀向天笑，去留肝胆两昆仑
  ——谭嗣同《狱中题壁》
```
```
哀公问：“弟子孰为好学？”孔子对曰：“有颜回者好学，不迁怒，
不贰过。不幸短命死矣。今也则亡，未闻好学者也。”

子曰："贤哉，回也！一箪食，一瓢饮，
在陋巷，人不堪其忧，回也不改其乐。贤哉，回也！"

——《论语 雍也篇》
```

## Original code  
* https://github.com/zeas2/Kirikiroid2/tree/1.3.8  
* https://gitee.com/weimingtom/kirikiroid2_fork/blob/master/vendor/Kirikiroid2_1.3.8_github_20180625.rar   

## NOTE
* It should not be used to play any commercial Japanese kirikiri2 game, although it's not very possible so far. It's not recommended to do this, no reason.
* It's not my effort, for any code modified by me. I just want to hack this code base.
* For me, I just want to know more about kirikiri2, just this.

## Status  
* Working in progress. No windowEx.dll support (No System.getMonitorInfo implementation), just be able to run a very simple demo data.xp3 (see top folder)      
* Windows support: (current not tested) Windows 7 success.  
* Android support: tested in MuMu emulator (emulate android x86 ?) under Win11 (Android 6.0.1), with many bugs now.    
* Linux support: only tested under Xubuntu 20.04   

## Bugs and references  
* (USB connect to device, then start listening on Android device) adb -d tcpip 5555  
(Find IP v4 like 192.168.1.XXX in device Android Wifi settings, then connect to device) adb connect 192.168.1.XXX  
```
我怀疑adb tcpip 5555是启用安卓设备的5555监听功能，所以这个命令正确的写法应该是adb -d tcpip 5555。
假如这个安卓设备不关机，也不断开wifi，就可以长期不执行这个adb tcpip，只需要执行一次，
随时都可以用pc的adb connect 192.168.1.XXX连接上 ​​​

我现在搞明白adb的wifi调试是用来做什么的了。如果设备的usb口被占用，例如接了手写板之类的外设，
就需要adb无线调试，但无线调试也有两种，模拟器上面的无线调试是指二维码pair，
但其实也可以用adb命令连接，例如
adb tcpip 5555和adb connect 192.168.1.2:5555来无线调试，
就是说android studio模拟器上的说明其实是用不上的
```
* RISC-V平台SDL2图形开发实战：从环境搭建到性能优化  
https://blog.csdn.net/weixin_32447969/article/details/161313050   
* My cocos2d-x linux version mod: cocos2d-x-3.17.2-linux_v3.tar.gz      
* About cocos2d-x linux version build:  
https://docs.cocos.com/cocos2d-x/manual/zh/installation/Linux.html    
https://docs.cocos2d-x.org/cocos2d-x/v3/zh/installation/Linux.html    
https://docs.cocos2d-x.org/cocos2d-x/v3/en/installation/CMake-Guide.html    
(dead) https://docs.cocos2d-x.org/manual/framework/native/getting-started/setting-up-development-environments/linux-environment-setup/zh   
* (TODO) 用最新的android studio直接编译jni部分(目前我是把jni动态库分开来编译), 可以参考whisper.cpp的写法(使用cmake), whisper.cpp-master_20260401.7z    
https://github.com/ggml-org/whisper.cpp/blob/master/examples/whisper.android.java/app/build.gradle  
https://github.com/ggml-org/whisper.cpp/blob/master/examples/whisper.android/lib/build.gradle  
当然也可以问ai, 它也许可以帮你生成一个cmake的写法(其实理论上可以同时支持cmake和ndk-build, 但我忘记在哪里见过,不过也无所谓了,反正我也很少用这种和java/kotlin代码一起编译的方式编译)  
* (TODO, not need, not good, not done, about cocos2d-x project cmakelists.txt format) 参考ai生成的cmakelists.txt的写法, 例如galgame_cocos2d-x_claude_deepseek_v3.tar.gz, 使用-DCOCOS2D_ROOT=xxxx的cmake参数, 或者把cocos2d-x-3.17.2.zip解压到cocos2d目录 (参考cmakelists.txt中的../cocos2d, **小心!不要把cocos2d-x-3.17.2目录解压在cocos2d目录内**), 然后把工程目录(例如galgame目录)放在cocos2d目录旁边. 如果使用此方法,需要另外执行cmake编译cocos2d下的代码, 否则会提示cannot find -lcocos2d    
see also https://github.com/weimingtom/galgame-cocos2d-x-using-ai/blob/master/galgame/CMakeLists.txt    
```
cmake_minimum_required(VERSION 3.10)
project(GalgameEngineDemo)

set(APP_NAME GalgameDemo)

# ============================================
# Point COCOS2D_ROOT to your cocos2d-x install
# e.g. set(COCOS2D_ROOT "/path/to/cocos2d-x")
# ============================================
if(NOT DEFINED COCOS2D_ROOT)
    message(WARNING "COCOS2D_ROOT not set. Set it to your cocos2d-x directory.")
    set(COCOS2D_ROOT "${CMAKE_SOURCE_DIR}/../cocos2d")
endif()
set(COCOS2DX_ROOT_PATH ${COCOS2D_ROOT})
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    add_definitions(-DLINUX)
    include_directories(before /usr/include/GLFW)
    link_directories(before ${COCOS2D_ROOT}/build/lib)
    #link_libraries(GLEW)
endif()
```
* Only support software renderer (软件渲染器) in the global settings, not support OpenGL renderer（OpenGL渲染器，实验性）  
* Android version: enter demo game->bottom bar->right button close->no response   
* Linux version: windowEx.dll System.getMonitorInfo is not found, it makes application crashing       
see https://github.com/weimingtom/kirikiroid2lite/issues/1  
https://github.com/krkrz/krkr2/blob/master/kirikiri2/trunk/kirikiri2/src/plugins/win32/windowEx/main.cpp  
* (TODO, not checked in msys2) _title->setTitleText("/"); //FIXME: don't display empty title button //FIXME: not test / in msys2
* (TODO) no cmake support
* src/core/tjs2/tjsUtils.cpp:struct tTJSCriticalSectionImpl written with pthread is too bad, need reimplementation

## History  
* 2025-10-11 : First running macos version on old Mac mini (Intel version) successfully.  
* 2025-10-10 : Building and running VisionFive2 and BPI-F3 versions successfully with OpenGL ES hardware accelerated, not softpipe, just with -Os not -O2 and -O3.  
* 2025-10-09 : First running msys2 version successfully.
* 2025-09-02 : Merge kirikiroid2-miyoo-a30 sources and compile linux version successfully.
* 2025-05-15 : Adding Android audio function and migrate to NDK r25, but Windows version compiling status is unknown.  
* 2024-12-21 : Adding Windows audio function.  
* 2020-06-25 13:23 : first commit on github, migrated from gitee to github, first available version for Android NDK and Win7 VS2013        
* 2019-03-17 : (gitee) Merge pthread project  
* 2019-02-02 : (gitee) Merge OpenCV2 project  
* 2018-08-11 : (gitee) No boost depend, use pthread instead  
* 2018-07-25 : (gitee) First available version with boost and vs2010  

## (Please Buy Steam Game if possible) Tested and Playable Supported Games
* [Unencrypted] Spring Days, Spring Days.rar    
https://code.google.com/archive/p/godxq1986/downloads    
* [Unencrypted] 第九日-the 9th day-, 试玩版 V2.0 (20160102)  
9th-trial - Exe(2016.1.12).rar       
https://the9thday.net/works/w1/download.php  

## (TODO) English kirikiri2 or kirikiriz games
* Kirikiroid2 Compatibility List (ENG)  
https://visuallyneko.wordpress.com/visual-novel-hacks/kirikiroid2-compatibility-list-eng/  
* [Unencrypted?, English version, translated by mirror moon] (注: 这个不是原版，这个是英文翻译版, Tsukihime Plus+Disc version 1.2) 115, 月姫 PLUS-DISC English translated by mirror moon, 月姫 PLUS-DISC English translated by mirror moon, [Fuwanovel] Tsukihime Plus+Disc/TsukihimePLUSDISC.zip, PLUS+DISC.eXe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.17.8.689, tvpwin32.exe, 2013/6/5  
* [Unencrypted?, exe is also Unencrypted can be open] https://www.vogons.org/viewtopic.php?t=53980, TR79.zip, Kara_no_Shoujo_trial, english translation, Kara no Shoujo (MangaGamer version; original version has different engine), TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.2.426, 2011/5/31 (I don't know if it is the steam version's trial), 壳之少女英文翻译版的试玩版(MangaGamer版, 可能就是官方英文版试玩版) , 这个TR79.zip好像也是来源于https://www.mangagamer.com, 网站内的试玩版(但下载需要注册)            
* (??? not tested) Kirikiroid2 - karanoshojo.zip, Kara no Shoujo, Fade in / fade out transitions are slow, Patch required. See also https://visuallyneko.wordpress.com/visual-novel-hacks/kirikiroid2-compatibility-list-eng/  

## (TODO, Please buy steam games) Not tested unencrypted or encrypted (need xp3filter.tjs) Japanese kirikiri2 or kirikiriz games  
* [Unencrypted?] 恋がさくころ桜どき 体験版, 恋花绽放樱飞时 体验版, sakusaku_trial.zip  
https://palette.clearrave.co.jp/product/sakusaku/download.html  
clear_0010t.zip, 【さくさく】恋がさくころ桜どき, 体験版  
https://dlsoft.dmm.co.jp/detail/clear_0010/    
https://sample9.dmm.co.jp/digital/pcgame/clear_0010/clear_0010t.zip    
* [Unencrypted?] from touchgal, 恋花绽放樱飞时.zip  
* [Encrypted] 《恋花绽放樱飞时》简体中文汉化补丁.exe  
* [Encrypted] LIKE×LOVE ～色川 鈴音～, LIKExLOVE2, LIKExLOVE2.zip, https://github.com/weimingtom/kirikiroid2lite/issues/1
* [Encrypted] リアル妹がいる大泉くんのばあい, 实妹相伴的大泉君, cheng141_with_xp3filter_complete_files.7z, cheng141_with_xp3filter_complete_files.7z, realsister_ons, (默示版, with realsister_chs.exe) [100528][ALcotハニカム]リアル妹がいる大泉くんのばあい [汉化硬盘版+RR3].rar, 日文版：2.31.2010.128, 2010/5/17, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 中文版2010/8/24, (日文版, data.xp3 is same as 默示版) (18禁ゲーム) [100528] [ALcotハニカム] リアル妹がいる大泉くんのばあい  
* [Encrypted] 115, 时停社, 嫁探iso版日语版,  [151127] [HULOTTE（ユロット）] 嫁探しが捗りすぎてヤバい。 [レーベル同梱] (iso+mds+jpg+rr3), 嫁探しが捗りすぎてヤバい。.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.411, 2015/11/26    
* [Encrypted] https://www.dmm.co.jp/mono/pcgame/-/detail/=/cid=1666apc11167/, 1666apc11167t.zip, 嫁探しが捗りすぎてヤバい。 体験版, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.411, 2015/10/26     
* [Encrypted] 恋课金普通版日文版, 我的未来是恋爱与氪金, with windowEx.dll, (TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.3.3.7, 2019/2/21) 僕の未来は、恋と課金と。.exe, (日文版, (18禁ゲーム) [190222] [Sonora] 僕の未来は、恋と課金と。～Charge To The Future～) koikakin.7z      
* [Encrypted] 恋课金体验版: koikakinTR.zip, koikakinTRH.zip  
* [Unencrypted? (Chinese patch is Encrypted exe) ] g弦上的魔王, g线上的魔王, (NOT FOUND) [あかべぇそふとつぅ]Ｇ線上の魔王, (ONLY PATCH, NOT GOOD, no data.xp3) [080529] [あかべぇそふとつぅ] G線上の魔王 中文补丁1.00＋SAVE.rar, (ONLY data.xp3) あかべぇそふとつぅ_Ｇ線上の魔王.rar (2008, TVP(KIRIKIRI) 2 core 2.29.9901.1022)  
```
http://bbs.2dgal.com/thread.php?fid=146
```    
* [Unencrypted?] (已散佚, 中文版和日文版都未找到文件, 只找到一个未压缩的中文补丁版带日文原版文件) 谁杀死了知更鸟, (NOT FOUND) 誰が殺したコマドリを_zh, (NOT FOUND) [スマイル戦機]_誰が殺したコマドリを, (baiduyun) 誰が殺したコマドリを.7z with 是谁杀了知更鸟.exe and 誰が殺したコマドリをCSA版.exe (TVP(KIRIKIRI) 2 core 2.31.2011.615) and plugin/windowEx.dll, (touchgal, include patch.xp3汉化补丁, 是谁杀了知更鸟.exe is TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2011.615, 2011/11/21) 是谁杀了知更鸟.zip, (touchgal, include 1.20简体中文化补丁 and patch.xp3, include 《是谁杀了知更鸟》1.20简体中文化补丁.rar) 【PCKR】是谁杀死了知更鸟.rar, (115, 默示版, with 是谁杀了知更鸟.exe and 誰が殺したコマドリをCSA版.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2011.615, 2011/11/21, patch.xp3 is Unencrypted cn patch, data.xp3 is Unencrypted) 誰が殺したコマドリを.rar        
```
■原版说明

■お問い合わせ先
スマイル戦機ホームページ　http://smilesenki.com/
本作のお問い合わせは上記ホームページの
「サポート＆お問い合わせ」までご連絡お願いします。

■汉化版说明

■特别注意                                                           
1.预定移植。禁转ACGF（包括移植）。移植发布的时间由移植者定。
3.BUG回报请到http://www.moetea.com/forum-80-1.html或http://tieba.baidu.com/p/1962586170回报。
3.百合赛高。
```
* [Unencrypted?] 恋爱0キロメートル中文版, (which version? different from Hazx version) 恋爱0公里.rar, (《恋爱0公里》Final（最终版） By Hazx) 《恋爱0公里》[本体+汉化补丁].rar, 恋爱0公里汉化补丁（除华线2h以外部分）完全汉化！.rar  
```
《恋爱0公里》Final（最终版） By Hazx
游戏版权（除补丁外）属日本游戏公司「ASa Project」所有。
请勿将游戏和补丁用于商业用途！
《恋爱0公里》资源整合：CG、音乐、歌曲、移植版、PSP版等等
http://chs.hmacg.net/game/renzero/
百度恋爱0公里贴吧：
http://tieba.baidu.com/f?kw=%C1%B5%B0%AE0%B9%AB%C0%EF
```
* [Encrypted (mobile version is unencrypted)] (rar and encrypted, with encrypted TenshinChs.exe and tenshinchs.chm, 2009/05/15, 2.31.2008.416, 2011/2/13 chs, plugin/windowEx.dll and tenshin.tpm and yuzuex.dll) 天神乱漫lucky or unlucky.mp4, (mobile version, unencrypted, small video.xp3 and voice.xp3, no exe, with TenshinChs.xp3, with patch.tjs) 天神乱漫.7z    
* [Unencrypted?] (zip, 高压版, kirikiroid2版, mobile version, 天神乱漫 Happy Go Lucky!! GPT高压（逆天全年龄），注：我认为全年龄不逆天好吧, no exe, with plugin dlls) 天神乱漫 Happy Go Lucky!!  
* [Encrypted, but cnpatch is uncrypted?] LC, (with lovelyxcation_cn.exe no version, with cnpatch.xp3 uncrypted) LOVELYxCATION_Ver0.9汉化补丁.rar, (with windowEx.dll, with ＬＯＶＥＬＹ×Ｃ∧ＴＩＯＮ.exe:TVP(KIRIKIRI) 2 core / Scripting Platform for Win32: 2.31.2009.620: 2011/5/14) LOVELYxCATION.ISO, (默示版? with lovelyxcation_cn.exe 2.31.2009.620, with LocaleSwitch.exe) [110624][暁WORKS-響-]LOVELY×CATION [V1.1汉化硬盘版(全DLC附)].rar     
```
【免责声明】

本游戏版权归原制作商所有，汉化部分版权归汉化成员共有。汉化版游戏仅供汉化研究教学之用，任何组织或个人不得以汉化版游戏用于任何形式的商业目的，对此产生的一切后果由使用方自负，汉化成员将不对此负任何责任。


组名啥的不需要
祝大家玩得愉快
2012.10.08
```
* [Encrypted, chs.exe also Encrypted] (with a large 寻找失去的未来_chs_120410.exe, with plugin/windowEx.dll and patch.tjs and xp3filter.tjs; 寻找失去的未来_chs_120410.exe can also be viewed as xp3, but also Encrypted) 寻找失去的未来kirikiroid专版.rar, 寻找失去的未来_chs_120410.exe is TVP(KIRIKIRI) 2 core / Scripting Platform for Win32 2.31.2011.615 2012/4/10, (with setup.exe 简体中文汉化包(2.31.2011.615)) 失われた未来を求めて.part1.rar:失われた未来を求めて.exe is TVP(KIRIKIRI) 2 core / Scripting Platform for Win32 2.31.2010.425 2010/11/17  
* [Unencrypted?] ロイヤルガーデン ～乙女に恋する皇子の戯曲～ 体験版, next_0210t.zip, royalgarden_trial, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, 2015/10/15, tvpwin32.exe  
https://dlsoft.dmm.co.jp/detail/next_0210/   
* [Unencrypted?] (115) 密室 硬盘汉化版.rar, (baidupan) 密室硬盘汉化版.rar, 无限轨道, one exe no xp3, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.28.1.9906, 2010/11/6, 密室.exe view exe as xp3     
* [Unencrypted] 木实鸣泣之时简体中文汉化版v1.0, 木实鸣泣之时.zip, konomi.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.22.5.865, 2005/4/7    
https://www.bilibili.com/opus/1160637774173306888  
```
「このみのなく頃に」
Copyright 2005, geo垢取得した中の人(などいないっ)

对应日版的konomi.zip, 而日版还有一个修改版konomi2.zip, 后面跟这个略有不同  
```
* [Unencrypted] このみのなく頃に, konomi.zip, 日本语版, single exe no xp3, view exe as xp3, konomi.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.22.5.865, 2005/4/7    
https://web.archive.org/web/20060707035637/http://www.geocities.jp/konominaku/konomi.zip  
https://web.archive.org/web/20051223034139/http://www.geocities.jp/konominaku/  
```
2005/ 4/08 (金)
【リンク】このみのなく頃に
＞タカくんを殺してこのみも死ぬに触発されたので作ってみますた。

「このみのなく頃に」→DL
タカくんを殺してこのみも死ぬに触発されたので作ってみますた。

「このみとなくコスモス」→DL
知人と悪乗りしてみました。


4/29 このみとなくコスモス Ver1.0 <del>後悔</del>公開
4/7 Ver1.0　公開
4/7 Ver1.1　アイコンを変更
```
http://www.aurora.dti.ne.jp/~sek/2005.html  
konomi2.zip, konomi.gif   
* [Unencrypted?] 百五十年目の魔法使い_体験版（音声あり）, 150mahou03.zip, http://www.pinkcc.sakura.ne.jp/downloadpage.html, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.330, 1.0.0.0, 2014/12/16
* [Unencrypted?, but cn patch is encrypted] オトメ＊ドメイン%E3%80%80体験版cn.rar, 115, otomedomain_trial, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, otomedomain_trial_cn.exe, 1.2.0.3, 2016/5/12; otomedomain_trial.exe, 1.2.0.3, 2016/4/22    
* [Unencrypted?] 115, VenusBlood -FRONTIER- International 特装版 (include 修正ファイル Ver1.0.1.rar, patch.xp3), VBFI.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.3.3.7, 2018/3/8      
* [Unencrypted?] ひよこストライク！体験版, 啾啾爱恋！体验版, hobe_0230t.zip, https://dlsoft.dmm.co.jp/detail/hobe_0230/, hiyo_tryfull.eXe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.2.426, 2011/11/22    
* [Encrypted] akbs_0051t.zip, 空色イノセント体験版, sorairo_innocent.exe, with windowEx.dll, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2015/8/24, 2.31.2013.411, https://dlsoft.dmm.co.jp/detail/akbs_0051/  
* [Unencrypted?] scfbht_0012t.zip, お嬢様と憐れな（こ）執事 体験版2, otorena_tr2, otorena_tr.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.411, 2017/1/23, https://dlsoft.dmm.co.jp/detail/scfbht_0012/  
* [Unencrypted?] d_050874t.zip, 幼馴染と十年、夏 体験版, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2012/8/23, 2.32.2.426, osana.exe, https://www.dmm.co.jp/dc/doujin/-/detail/=/cid=d_050874/  
* [Unencrypted?] 幼驯染与十年之夏(解压密码：御宅同萌).zip, 中文版, no exe, one xp3, kirikiroid专版  
* [Unencrypted?] 幼驯染と十年、夏.rar, 中文版, with exe, one xp3, osana.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.2.426, 2012/8/5  
* [Unencrypted?, Unencrypted scn] 964moe5006t.zip, Marguerite Sphere-マーガレット スフィア- 体験版, https://www.dmm.co.jp/mono/pcgame/-/detail/=/cid=964moe5006/, Marguerite_t.exe, less plugin dlls, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.30.2.416, 2010/12/14   
* [Unencrypted?] 中文版, 默示版, セヴンデイズ あなたとすごす七日間（７days —与你共度的七日间—）.zip, view exe as xp3, very large exe ７days —与你共度的七日间—.eXe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.2.426, 2017/10/15, with some patch?.tjs files   
* [Unencrypted?] phoj_0002t.zip, 俺と彼女がミステリーな件について 体験版 Kanoken_Trial_DCE, Kanoken.eXe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.2.426, 2013/6/28, https://dlsoft.dmm.co.jp/detail/phoj_0002/  
* [Unencrypted?] 1808apc10450t.zip, 俺と彼女がミステリーな件について 体験版 Kanoken_Trial_01, Kanoken.eXe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.2.426, 2013/6/14, https://www.dmm.co.jp/mono/pcgame/-/detail/=/cid=1808apc10450/ 
* [Unencrypted?] 2197acm101t.zip, 2197acm101t.7z, はるかどらいぶ！体験版, Haruka Drive!体験版, https://www.dmm.co.jp/mono/pcgame/-/detail/=/cid=2197acm101/, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.30.2.416, 2018/10/27    
* [Unencrypted?] [161014][LASS]Liber_7 永劫の終わりを待つ君へ_中文体验版.rar, 默示版?, 为什么exe图标都换成默示版? TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2013/4/26, 2.31.2013.330  
* [Unencrypted?] touchgal, Liber7献给在永劫终末等待着的你.zip, mobile version, no exe, with plugin dlls, with patch.tjs  
* [Unencrypted?] 默示版, Liber_7 永劫の終わりを待つ君へ（献给在永劫终末等待着的你）.rar, with patch.tjs, with Liber_7.exe but no plugin dlls, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.330, 2017/6/28   
* [Unencrypted?] touchgal, 比默示版更大但好像不是默示版, Liber_7 献给在永劫终末等待着的你.zip, with patch.tjs, with Liber_7.exe but no plugin dlls, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.330, 2017/6/28   
* [Unencrypted? include update.zip] 她和我的恋爱日常体验版, 女友和我的恋爱日常体验版, russ_0227t.zip, lovelyday_update_1.01.zip, 彼女と俺の恋愛日常_体験版_101, https://dlsoft.dmm.co.jp/detail/russ_0227/, lovelyday_tr.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2016/12/14, 2.31.2013.330      
* [Unencrypted?] iso版, 916828彼女と俺の恋愛日常（ラブリーデイ） 初回版.rar, lovelyday.exe, 2.31.2013.330, 2017/1/13, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32  
* [Unencrypted?] touchgal, 【KR】女友与我的恋爱日常.7z, mobile version, no exe  
* [Unencrypted?] touchgal, 寄宿之恋.zip, 寄宿之恋手机版, mobile version, no exe  
* [Unencrypted?] ひとつ屋根の、ツバサの下で　体験版, http://harmorise.jp/tsubasa/#trial, hitotsuba_trial.zip and hitotsuba_patch.zip (patch not checked), TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, tvpwin32.exe, 2018/1/26, 在同一屋檐的羽翼之下体验版, 同一屋檐下、羽翼下的故事体验版     
* [Unencrypted?] d_160864t.zip, 男性を癒やし抜く機械 体験版, https://www.dmm.co.jp/dc/doujin/-/detail/=/cid=d_160864/, sexualis_trial.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.2.426, 2019/8/24  
* [Unencrypted?, include update] russ_0136t.zip, yumekoi_update_1.05.zip, ゆめこい 〜夢見る魔法少女と恋の呪文〜 体験版 and アップデータ 1.05, https://dlsoft.dmm.co.jp/detail/russ_0136/, yumekoi_tr.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.411, 2013/4/30, yumekoi_update_1.05.zip no exe  
* [Unencrypted?] ggs_1054t.zip, https://dlsoft.dmm.co.jp/detail/ggs_1054/, 妹吻体验版, お兄ちゃん、キッスの準備はまだですか？体験版ver101, お兄ちゃん、キッスの準備はまだですか？体験版ver101.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.330, 2016/4/4, 妹吻    
* [Unencrypted?] views_0346t.zip, https://dlsoft.dmm.co.jp/detail/views_0346/, 1/2 summer 体験版, summer.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2012/6/7, 2.31.2011.615  
* [Unencrypted?] russ_0145t.zip, https://dlsoft.dmm.co.jp/detail/russ_0145/, 迷える2人とセカイのすべて 体験版, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2014/9/19, 2.31.2013.330   
* [Unencrypted?] hobc_0347t.zip, https://dlsoft.dmm.co.jp/detail/hobc_0347/, 波間の国のファウスト　体験版１, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2011.615, 2012/4/6  
* [Unencrypted?] hobe_0108t.zip, https://dlsoft.dmm.co.jp/detail/hobe_0108/, 春萌 〜はるもい〜 体験版, harumoi.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.24.3.893, 2006/2/11  
* [Unencrypted?] russ_0144t.zip, https://dlsoft.dmm.co.jp/detail/russ_0144/, 少女神域∽少女天獄 体験版, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2012.1127, 2013/4/3  
* [Unencrypted?] crnt_0001t.zip, なつくもゆるる　ＷＥＢ体験版, 夏日云悠悠体验版, https://dlsoft.dmm.co.jp/detail/crnt_0001/, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.330, 2013/5/21  
* [Unencrypted?, open exe as xp3] akeyoruR.zip, 明けない夜が来る前に, https://gensou1945.sakura.ne.jp/akeyoru.htm, 没有黎明之夜来临之前 日语版, https://www.ourplay.net/rank/detail/22551, akeyoruR.exe, one exe no xp3, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.2.426, 2021/12/23   
* [Unpacked, with tyrano tyranoscript and html5] 沒有黎明之夜來臨之前_v1.1.apk  
* [Unencrypted?, open exe as xp3] 【PC】没有黎明之夜来临之前.mp4, akeyoru.CHT.20180507.exe (jp version is akeyoru.exe), TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.2.426, 2018/5/7 (akeyoru.exe is 2012/3/18)  
* [Unencrypted?] Re：LieF 〜親愛なるあなたへ〜 体験版, Re:LieF 〜献给亲爱的你〜体验版, Re:LieF 〜献给亲爱的你〜 Re:LanguagE, https://store.hikarifield.co.jp/shop/relief, https://dlsoft.dmm.co.jp/detail/rask_0001/, rask_0001t.zip, ReLieF_TriaL, ReLieF_TriaL.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.3.3.7, 2016/9/24    
* [Unencrypted?] chbld_0002t.zip, カミツレ～７の二乗不思議～　体験版, カミツレ〜7の二乗不思議〜 体験版, カミツレ　体験版.exe, kamitsure_trial_0225a, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, https://dlsoft.dmm.co.jp/detail/chbld_0002/, 2.31.2013.330, 2015/2/25   
* [Unencrypted?] hiqua_0005t.zip, ひとなつの 体験版, https://dlsoft.dmm.co.jp/detail/hiqua_0005/, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.330, 2014/3/27 (2014/1/30)      
* [Unpacked] 2-4875934262-cd.iso, 1-4875934262-lowres.pdf, https://archive.org/details/4875934262_game_production_using_kirikiri_and_kag/0-4875934262/,  吉里吉里/KAGではじめるゲーム制作 : タグでノベルゲームが簡単にできる!, kr2_218r2.lzh, krkr.eXe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.18.0.713, 2003/3/6   
* [Unencrypted?, .scn] d_733479t.zip, ダンジョンアンドブライド体験版, 地下城与新娘体验版, https://www.dmm.co.jp/dc/doujin/-/detail/=/cid=d_733479/, demo.exe and demo64.exe, demo.exe:TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.2.426, 2010/10/26, demo64.exe: TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.3.3.7, 2016/8/10  
* [Unencrypted?] NagaruboshiTrial.exe, 流る星 -a wish star- 体験版, RJ01214934_trial.zip, https://nanacan.babymilk.jp/nagaruboshi/, https://www.dlsite.com/maniax/announce/=/product_id/RJ01214934.html, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.2.426, 2024/7/9  
* [Unencrypted, one exe, no xp3, plugin outside, open exe] harvest12_trial.exe, 「収穫の十二月」体験版DL, http://www.talestune.com/h12/h12do.html, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.30.2.416, 2011/2/24  

* ===NOTE, 以下仅记录===
* _ons_all_1, Downloads_index_20211026.rar, krkr游戏目录.xlsx, 约346行, ONS目录.xlsx, 约180行, _ons_all_2        
```
万人迷游戏2019整理资源表（请各位同学珍惜，不要到处传播，被封盘就没了）
```
* (TODO) 去看咸鱼上的galgame
* (TODO) 百度org.tvp.kirikiri2 apk，看用什么游戏做例子
* (TODO) [C82][CLIC_CLAC]田舎でシよう！京都編
* (TODO) [WAVESTAR] SPARKLE!!～ギリギリ家庭教師Lesson～
* (TODO) [WHEEL] ひのまるっ
* (TODO) [Wheel-Soft]大宇宙の誇り
* (TODO) KRKR制作范例.zip
* (TODO) 東京封鎖 ～キミが隣にいた昨日～  
* (TODO) 響野さん家はエロゲ屋さん！, 响野家的工口游戏店, https://dlsoft.dmm.co.jp/detail/hobe_0493/   
* (TODO) 夢か現かマトリョーシカ, 	梦与现实的联理结, https://www.dmm.co.jp/mono/pcgame/-/detail/=/cid=1833apc10500/   
* (TODO) 車輪の国、向日葵の少女, ??? 車輪の国、悠久の少年少女
* (TODO) 妹のセイイキ
* (TODO) 彼女のセイイキ
* (TODO) 桜ひとひら恋もよう, 樱舞落花恋模样
* (TODO) タマユラミライ, 玉响未来
* (TODO) 光輪の町、ラベンダーの少女, 光轮之町、薰衣草之少女
* (TODO) ? 桃色恋恋
* (TODO) ? 猫神大人与七颗星星
* (TODO) 枯れない世界と終わる花, 永不枯萎的世界与终焉之花
* (TODO) 出会って5分は俺のもの！時間停止と不可避な運命, 相见5分属于我！ 时间停止和不可避的命运  
* (TODO) 真愛の百合は赤く染まる, 真爱百合, 染成红色的真爱百合
* (TODO) お兄ちゃん、キッスの準備はまだですか？ エッチの準備もまだですか？, 妹吻FD
* (TODO) はるまで、くるる, 春开意遥遥, 春开，意遥遥    
* (TODO) ちいさな彼女の小夜曲, 娇小少女的小夜曲
* (TODO) 彼女と俺の恋愛日常, 女友与我的恋爱日常   
* (TODO) J.Q.V 人類救済部 ～With love from isotope～, J.Q.V人类救济部 体验版  
* (TODO) るいは智を呼ぶ, 智以类聚
* (TODO) 祝祭の歌姫 ―君と紡ぐ明日への歌―
* (TODO) 11eyes－罪と罰と贖いの少女－  
* (TODO) 将軍様はお年頃    
* (TODO) 幼なじみは大統領, osana_tri.exe   
* (TODO) 变恋黑历史, 変恋≒黒歴史  
* (TODO) ワガママハイスペック, 任性High Spec
* (TODO) 桜吹雪～千年の恋をしました～, 樱吹雪  
* (TODO) 夏雪 ～summer snow～
* (TODO) 忠臣蔵46+1, 忠臣藏46+1
* (TODO) 黄昏のシンセミア, 黄昏的禁忌之药
* (TODO) 月影のシミュラクル -解放の羽-, 月影魅像 -解放之羽-, https://www.hikarifield.co.jp/tsukikage/  
* (TODO) ??? Deep One
* (TOOD) ゴスデリ -GOTHIC DELUSION-, 哥特妄想
* (TODO) Clover Day's  
* (TODO) 9-nine-ここのつここのかここのいろ, 9-nine-九次九日九重色
* (TODO) 魔法使いの夜, 魔法使之夜
* (TODO) Fate/hollow ataraxia, FHA  
* (TODO) Fate/stay night, 命运之夜 (这是我的说法不是常用译名, 一般译作: 命运之夜, 或, 命运守护夜)     
* (TODO) 幼なじみとの暮らし方
* (TODO) ひまわりのチャペルできみと
* (TODO) 接待倶楽部
* (TODO) FairChild -フェアチャイルド
* (TODO) 機械仕掛けのイヴ 〜Dea Ex Machina〜
* (TODO) SWAN SONG
* (TODO) 水平線まで何マイル?
* (TODO) se・きらら
* (TODO) 1999ChristmasEve
* (TODO) おれのなつやすみ2
* (TODO) ゾウディアック
* (TODO) (?nscripter, 其实是移植成英文版才变成krkr2引擎，原版不是) 月姫PLUS+DISC   
* (TODO) 花帰葬  
* (TODO) ひまわり
* (TODO) 継照～ツギノテラス～
* (TODO ?) 魔法少女的哥哥～拙劣谎言和不良少年～, 魔法少女的哥哥, 魔法少女の兄 ～下手な嘘と不良少年～
* (TODO) campus_notes_vol2_free.1.0.0.zip, Campus Notes vol.2 フリー化- 4th cluster 筑波大学発　ゲーム制作スタジオ, http://4th-cluster.com/news/vol2_free/
* (TODO) 
* ===NOTE，以下仅记录===
* [Unencrypted, but .ks.scn]  torp_0030t.zip, 恋する乙女と守護の楯 ～薔薇の聖母～ 体験版, https://dlsoft.dmm.co.jp/detail/torp_0030/, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.330, 2016/2/11      
* [Encrypted] 日文版，神頼みしすぎて俺の未来がヤバい。.part1.rar, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.3.3.7, 2017/3/23  
* [Encrypted] 五色浮影绽放于花之海洋中文版==hananono steam中文完整版带DLC（不能在设置选其他语言？）, 5IO.part1.rar, hananono steam version with adult.xp3, 1.2.0.3, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, tvpwin32, 2022/4/25  
* [Encrypted] 夢幻のティル・ナ・ノーグ体験版.zip, kirikiriz, with windowex.dll, https://azarashi-soft-plusone.nexton-net.jp/tirnanog/trial.html      
* [Encrypted] 五色浮影绽放于花之海洋日文体验版, 花の野に咲くうたかたの, 体験版, akbs_0048t.zip, https://dlsoft.dmm.co.jp/detail/akbs_0048/  
* [Encrypted] 花钟kanade第一章体验版, kanade-gram_ch1-trial.zip, https://nanawind.jp/product/prj06/chapter1/#download   
* [Encrypted] 未来世界的planeta体验版, ミライセカイのプラネッタ　体験版, Planeta_Trial.zip, Planeta_Trial2.zip, http://www.libre-soft.jp/planetta/dl.html  
* (TODO) 默示版(?), 16年8月6日磁力链接整合, 汉化游戏磁力链合集, site_20260218.txt, 115  
* [Encrypted] [140328][ALcot]Clover Day's [kirikiroid2版].rar, 115, Kirikiroid2_1.2.4beta.apk, XP3Player_1.2.4beta.ipa, with xp3filter.tjs and patch.tjs, no exe          
* [Unencrypted, but .ks.scn, cn patch in exe?] (彼女のセイイキ.exe, 2014/12/9, kanojo_chs_151022.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, 2015/10/22)[141219][feng]彼女のセイイキ [汉化硬盘版].rar
* [Unencrypted, but .txt.scn] 魔女と剣と千の月　体験版, torp_0032t.zip, https://dlsoft.dmm.co.jp/detail/torp_0032/, http://kai-soft.jp/MTS-WEB/index.html     
* [Unencrypted, but .txt.scn] 115, OPPAI Academy Big, Bouncy, Booby Babes  
* [Encrypted] 115, 不可視の薬と数奇な運命, 时停社, 不可视之药与坎坷的命运, 透明药  
* [Encrypted] 115, 神様のような君へ, 献给神明般的你  
* [Encrypted and .ks.scn] 115, NEKOPARA - CATS PARADISE, 猫娘乐园, 艹猫, 猫娘乐园第1卷  
```
请买正版, please buy steam game
```
* [Encrypted and .ks.scn] 115, Neko Para Vol.2 ～Shimai Neko no Shukure～ (replace ～ with ~), 猫娘乐园第2卷, 艹猫2
```
请买正版, please buy steam game
```
* [Encrypted] 115, Berry’s ～ベリーズ～ 初回版, Berry's.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.411, 2013/6/27    
* [Encrypted] 115, 恋騎士 Purely☆Kiss 初回限定版, koikishi.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2011.615, 2011/9/19    
* [Encrypted and .txt.scn] 115, オトメ＊ドメイン パッケージ版, otomedomain.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, 2016/6/23    
* [Encrypted] baidupan, 猫vol1.rar, with exe, with patch.tjs and xp3filter.tjs, with psbfile.dll  
* [Encrypted] baidupan, 猫vol2.rar, .ks.scn, with exe, with patch.tjs and xp3filter.tjs, with psbfile.dll  
* [Encrypted] GINKA.appimage, linuxgame  
* [Encrypted] ATRI.appimage, linuxgame  
* [Unencrypted, but .txt.scn] 少女领域.Appimage, shaonvlingyu_appimage_extract_game.tar.gz, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, 2023/8/30, with exe and patch.tjs, one data.xp3, 可能是默示版, LC_ALL=zh_CN.utf-8 ./shaonvlingyu.Appimage      
* (TO BUY) G-senjou no Maou - The Devil on G-String  
https://store.steampowered.com/app/377670/Gsenjou_no_Maou__The_Devil_on_GString/  
G弦上的魔王steam版英文版  
* [Unencrypted?, but some encrypted, but .txt.scn] island diary (1).zip, mobile version, kirikiroid2 version but with exe, not steam version (?), adult version, with KrkrExtract.db and KrkrUniversalPatch.dll and IslandDiary_Patch.exe, IslandDiary.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, tpwin32.exe, 2021/3/1, 1.2.0.3  
* [Encrypted, and .txt.scn] Island Diary.zip, pc version, steam version, adult version, IslandDiary.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, tpwin32.exe, 2021/7/8, 1.2.0.3   
* [Unencrypted?, but data.xp3's tjs encrypted, ks unencrypted] kaguya_0076t.zip, あやめの町とお姫様 体験版, 菖蒲的城镇与公主日文体验版, https://dlsoft.dmm.co.jp/detail/kaguya_0076/, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.411, 2013/11/27    
* [Unencrypted?, but data.xp3's and data.chs's tjs encrypted, ks unencrypted] 菖蒲的城镇与公主.zip, あやめの町とお姫様.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.411, 2013/12/6, with ayameno cn.exe and KRPatch.dll and some 补丁   
* [Unencrypted? but encrypted scene.sdb] ggs_0861t.zip, 樱花开了。体验版, さくら、咲きました。　体験版２．０, https://dlsoft.dmm.co.jp/detail/ggs_0861/, sksk.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2010.425, 2012/7/27  
* [Encrypted and encrypted scene.sdb] 樱花开了汉化硬盘版.7z.001, 樱花开了。.zip (with savedata xp3), sksk.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2010.425, 2012/7/26  
```
【SORAHANE社新作销量不好，有爱请支持正版】
Download版：http://gyutto.com/i/item110814
包装版日亚：http://www.amazon.co.jp/dp/B007V2RUW6  虎穴：http://www.toranoana.jp/mailorder/article/21/0006/52/72/210006527212.html
安卓全年龄版：http://moeapp.net/special/skski.html
小说版日亚：http://www.amazon.co.jp/dp/4891991003/
```
* [Encrypted] 1578apc11257t.zip, 間宮くんちの五つ子事情 体験版, https://www.dmm.co.jp/mono/pcgame/-/detail/=/cid=1578apc11257/, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.411, 2016/1/27    
* touchgal  
* 05号机, 05的资源，入口在gh首页，https://github.com/butter255  
* [Encrypted] 【XX汉化组】妹之形-中文化补丁v1.01.zip, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, imokata_cn.exe, cn.xp3, 30.tru, 2.31.2011.615, 2019/6/3  
```
【说明】
1.本作品汉化补丁由【XX汉化组】制作发布，仅供学习交流使用，
  下载后请于24小时之内删除，如果喜欢请购买正版。

2.【XX汉化组】保留游戏汉化的所有权益，并且游戏的相关制作人员均可在其各自的工作范围内享有本游戏的相关权益。
  任何个人和组织不得将本游戏及其相关的衍生产品用于任何的商业和营利行为。

3.我们欢迎任何的个人和组织基于本游戏制作相关的非商业营利性质的衍生产品。

4.我们欢迎任何非商业营利性质的网站转载本游戏，但是必须保证本游戏的准确性、完整性和安全性，
  并且不得作出任何形式的修改，更不得擅自标谤为自已的作品。
  任何转载本游戏的网站在其相关网页中必须注明本汉化由【XX汉化组】制作发布。

5.因为本游戏的制作条件有限，本游戏难免会存在一些问题，望多多谅解。
  由于大部分人是第一次参与，所以难免有些不足之处，不过我们会不断进步改正。
  如果发现本游戏存在任何问题，或者你有什么意见或建议，请与我们联系，我们会尽快确认相关的问题并加以解决。

6.此补丁翻译完成百分之百，校对百分之百，润色初步完成，由于部分翻译的进度问题拉了后腿，
  还有人偷懒没有好好做，所以不断改正当中，翻译有问题或者不小心漏了可以进行联系修改，
  我们会越做越好，不断努力，谢谢大家支持，以防万一没看到。

7.关于雪人和幸人因为发音一样，然而和剧情有点关系，虽然男主后面改成幸人了，不过一个是片假名一个是片假名，
  发现的时候因为翻译的关系全部变成了雪人，现在要一个一个找就得从头到尾检查，请大家多多包涵，咪塔其实是知道一部分内情的，
  所以一直叫男主幸人，不过大家就不用纠结名字了，知道谁是哪个就行了。吃一堑长一智，以后不会再犯了。还有标点符号有点问题

8.润色好不容易找了几个人和我一起分了，我润色是前面的一句一句看过去改的，一个人从头到尾根本没有这么多时间精力，希望找的几个人还可以吧。
  不过接下来我还是会挤出时间看一句改一句，等我全部通关了会再发一个我从头到尾检查一遍的补丁吧。如果有问题大家可以截图告诉我哪里，我之后搜索一改也方便。

9.本次参与人员大部分都是第一次，大家很多人也是上班族，利用一点点休息时间挤出来完成，了解一个心愿。把这部游戏完坑，此游戏也是本汉化组第一个gal，
  很有纪念意义，还有感谢空穜的支持，不断帮忙完善补丁。

10.本来繁体字是想边检查边改的，然而因为日语的关系习惯了，就算看简体字夹杂繁体字或者反过来也没有违和感，结果给完全忘记了，多多见谅，
   之后如果修改文本看到了会修改的，如果有哪里漏了截图一下log的历史文本 找起来方便。

11.下一个游戏开坑bl，有喜欢的请加群，之后会投票决定。

【其他说明】
1.汉化版补丁包括imokata_cn.exe、cn.xp3、krmovie.dll、30.tru（或者60.uso），运行时请检查补丁的完整性。

2.为此补丁制作汉化硬盘版可能会无法运行。

3.追加了OP视频60FPS补丁，在“OP视频60FPS补丁”文件夹中，使用说明请看文件夹内的“说明.txt”。

4.因为在非PC平台上运行汉化而出现的问题一概不提供支持。

5.启动时可能会有几秒钟的卡顿（视CPU计算能力），属于正常现象。

6.有时候在退出游戏后会提示TVP(KIRIKIRI2)已停止工作，属于正常现象。这是由于控制台还没被关闭而导致的问题。

7.游戏运行中如果快进得太多或者其他原因导致CPU负荷增加可能会导致游戏停止工作，请做好存档。

8.有可能会在播放ED时闪退，两种解决办法：
	1）到ED时疯狂按右键跳过ED。
	2）使用快速存档存储，用日文版跳过ED。

9.本补丁可能无法在精简版本的Win7系统或者服务器版本上运行。

10.本补丁不能在krkroid2、ex等模拟器上运行。若有移植意向，请直接联系我们：
```
* [Encrypted, include cn.xp3 and data.xp3, very few are Unencrypted] 【硬盘】妹之形解压密码终点, 之形.part1.rar, imokata_cn.exe, 2019/6/3, イモウトノカタチ.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2011.615, 2012/8/30    
* [Encrypted] has_0044t.zip, https://dlsoft.dmm.co.jp/detail/has_0044/, かりぐらし恋愛体験版, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.4.0.8, 2017/12/25    
* [Encrypted] touchgal pc版, 寄宿之恋.part1.rar, kari_cn.exe, 2019/6/12, かりぐらし恋愛.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.3.3.7, 2016/8/10, 【XX汉化组】《かりぐらし恋愛》简体中文化补丁V1.02.rar
```
【汉化说明】
1.本补丁由【XX汉化组】制作，首发于XXXXXXXXXXXXXXXXXXX，请勿将本补丁随意改动、移植。
2.本补丁仅供日语学习参考使用，如果您喜欢这个游戏，请购买正版再使用本补丁。
3.本补丁完全免费，从未参与任何形式的收费活动，由此造成的损失与本组无关。
4.本补丁严禁用于任何商业盈利用途，包括但不限于直接贩卖、作为各种商品的附赠品、
众筹、在补丁中附加捐款信息、附带盈利性组织信息及收费群号。
5.如果您在淘宝等平台上购买到本补丁内容，请直接给卖家差评。
6.请勿直播或者录播本补丁内容，由此造成的后果与本组无关。
7.若因上述行为触犯法律，本组不承担任何责任。
8.请勿将本游戏汉化录像上传到Bilibili等大型视频网站。
【其他说明】
1.汉化版补丁包括kari_cn.exe、CN_VM.YKS、CN_VM.YKS2、MOVIE.YKS、UPDATE101.YKS，
运行时请检查补丁的完整性。
2.为此补丁制作汉化硬盘版可能会无法运行。
3.因为在非PC平台上运行汉化而出现的问题一概不提供支持。
4.启动时可能会有几秒钟的卡顿（视CPU计算能力），属于正常现象。
5.游戏运行中如果快进得太多或者其他原因导致CPU负荷增加可能会导致游戏停止工作，请做好存档。
6.本补丁可能无法在精简版本的Win7系统或者服务器版本上运行。
7.如需移植，请联系我们。
```
* [Unencrypted? but .txt.scn] atled -everlasting song- (iso+rr).part1.rar, iso版, 日版, -atled-everlasting song.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2012/7/14, 2.31.2011.615  
* [Unencrypted? but .txt.scn] 1536apc10177t.zip, -atled- everlasting song 体験版, https://www.dmm.co.jp/mono/pcgame/-/detail/=/cid=1536apc10177/, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2011.615, 2012/6/10    
* (TO BUY) Momoiro Closet的steam版英日版, ももいろクローゼット   
https://store.steampowered.com/app/800180/Momoiro_Closet/    
* [Encrypted] [180427] [フロントウイング] ももいろクローゼット 通常版.zip, touchgal pc version, moroclo.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, tvpwin32, 2018/4/16, 可能是日版带DRM不能exe直接运行, 很可能不是steam版没有steam的dll      
* [Encrypted, very few is Unencrypted] よつのは四叶草.rar, [低压MK2&修正A3]よつのは四叶草, with XP3Viewer.exe and xp3viewer.dll and xp3filter.tjs and patch.tjs and backup.exe, krkr.eXe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.24.0.893, 2010/8/27  
```
------------------------------- 更新日志 -----------------------------
2010.9.28 内测工作结束

HAIKUO-SOFT作品，此公司作品不多，但有一个共通点，就是选项复杂....不过总体来讲游戏本身设计的是非常不错的，剧情人设都很赞，萌点很多，CG都有对应的回想，为了游戏的趣味性，全CG档慎用--
另外重新运行汉化补丁可以修改对话界面的字体，设置好的字体是动漫体--

小白在此感谢XXXXX汉化组，感谢坑娘，两年辛苦了--
```
* [Encrypted] akbs_0105t.zip, きゃらぶれーしょん！ 〜乙女は恋してキャラぶれる〜体験版, https://dlsoft.dmm.co.jp/detail/akbs_0105/, charabure.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, 2016/9/3, 性格摇摆体验版, 恋爱少女人格崩坏体验版      
* [Encrypted, tpm?] cuffs_0001t.zip, 倉野くんちのふたご事情体験版, https://dlsoft.dmm.co.jp/detail/cuffs_0001/, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2012.831, 2012/10/24  
* [Encrypted, few are unencrypted, but .txt.scn] akbs_0120t.zip, 白詰指輪 ～四つ娘の花嫁 俺、全員選びました～　体験版, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, 2020/2/26, https://dlsoft.dmm.co.jp/detail/akbs_0120/     
* [Unencrypted, but .txt.scn] 2095apc12465t.zip, ケモノ娘の育て方  体験版, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, 2018/9/28, https://www.dmm.co.jp/mono/pcgame/-/detail/=/cid=2095apc12465/        
* [Encrypted] https://dlsoft.dmm.co.jp/detail/cabbage_0002/, cabbage_0002t.zip, cabbage_0002t2.zip, 星恋＊ティンクル 体験版 and Hシーン体験版, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, 2016/10/26 2017/1/17    
* [Encrypted] https://dlsoft.dmm.co.jp/detail/hed_0005/, hed_0005t.zip, リンパに ATATA！ 〜メス牡蠣ミルクどぴゅらっしゅ〜 体験版, atata.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.4.0.8, 2022/2/15   
* [Encrypted] https://dlsoft.dmm.co.jp/detail/akbs_0098/, akbs_0098t.zip, 如月真綾の誘惑（おねえちゃんのゆうわく）体験版,  TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, 2017/7/8  
* [Encrypted] https://dlsoft.dmm.co.jp/detail/has_0112/, has_0112t.zip, フタマタ恋愛体験版, 恋爱成双体验版, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.3.3.7, 2022/3/15   
* [Unencrypted, but .ks.scn] https://dlsoft.dmm.co.jp/detail/views_0406/, views_0406t.zip, ひこうき雲の向こう側　体験版, 航迹云的彼方 体验版, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2011.615, 2014/3/4  
* [Unencrypted, but .ks.scn] https://www.lumpofsugar.co.jp/product/rurizakura/, Rurizakura_trial.zip, 琉璃樱体验版, 瑠璃櫻 体験版, 【瑠璃桜】体験版 (actually 瑠璃櫻), 瑠璃桜　体験版.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, 2023/3/23  
* [Unencrypted, but .ks.scn] http://kai-soft.jp/BSC/download.html, 青い空のカミュ ＷＥＢ体験版 （2019年02月21日公開）, CamusInTheSky_TR_web.zip, 青い空のカミュ　体験版, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, 2019/2/21, 青空下的加缪体验版, dmmgames_0096t.zip, https://dlsoft.dmm.co.jp/detail/dmmgames_0096/        
* [Encrypted] https://dlsoft.dmm.co.jp/detail/akbs_0125/, akbs_0125t.zip, 水蓮と紫苑 体験版, sts.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.4.0.8, 2020/10/21  
* [Unencrypted, but .txt.scn] https://dlsoft.dmm.co.jp/detail/akbs_0116/, akbs_0116t.zip, 交汇协奏曲体验版, Cross Concerto体验版, クロスコンチェルト　体験版, CrossConcerto.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, 2019/6/24  
* [Encrypted, and .ks.scn] views_0557t.zip (include 2 games), https://dlsoft.dmm.co.jp/detail/views_0557/, 茜色の境界線 体験版, kanesen.exe (2 exe files), TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, 2017/6/9, 2017/6/16  
* 关于krkr2的版本问题    
https://zhuanlan.zhihu.com/p/140729253    
https://tieba.baidu.com/p/7403137918    
https://tieba.baidu.com/f?kw=吉里吉里&fr=pb   
用kirikiri制作galgame都要会什么，怎么做呀？  
https://tieba.baidu.com/p/6518548832  
* [Encrypted] sukisuki_trial, 1659apc10453t.zip, https://www.dmm.co.jp/mono/pcgame/-/detail/=/cid=1659apc10453/, ずっとすきして たくさんすきして 体験版, 挚爱随行 倾慕相伴 体验版, 挚爱相随 倾慕相伴 体验版, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2012.1127, 2013/6/13  
* 真红小站, shinnku.com, ons集合约162个, krkr集合约468个, 注:我没下载过    
* indienova 独立游戏, kirikiri超过180个, 但具体数量不明，nscripter有50个  
https://indienova.com/gamedb/engine/kirikiri/p/1  
https://indienova.com/gamedb/engine/krkr2/p/1  
https://indienova.com/gamedb/engine/nscripter/p/1  
* SteamDB, KiriKiri约478个, Nscripter约30个  
https://steamdb.info/tech/Engine/KiriKiri/  
https://steamdb.info/tech/Engine/NScripter/  
* IGDB, kirikiri约263个, Nscripter约53个  
https://www.igdb.com/game_engines/kirikiri   
https://www.igdb.com/game_engines/nscripter  
https://www.igdb.com/game_engines/onscripter  
* [Encrypted] bokukimi_trial, 僕はキミだけを見つめる 体験版, 我只注视着你 体验版, https://dlsoft.dmm.co.jp/detail/sesyg_0016/, sesyg_0016t.zip, bokukimi.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.30.2.416, 2015/10/4    
* [Unencrypted, but .txt.scn] sumikko7_akikuru_trial, あきゆめくくる体験版, 秋夜梦萦萦 体验版, https://dlsoft.dmm.co.jp/detail/crnt_0002/, crnt_0002t.zip, あきゆめくくる体験版.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.330, 2016/11/17    
* [Unencrypted, but .snr] views_0513t.zip, PuppetEngine（ぱぺっとエンジン）, 月光アルスマギカ −不可逆神域の少女たち− 体験版, ta_trial, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.411, 2015/2/18  
* [Encrypted] cuffs_0009t.zip, あま恋シロップス 〜恥じらう恋心でシたくなる甘神様の恋祭り〜 体験版, 甘神大人的糖浆恋祭 体验版, https://dlsoft.dmm.co.jp/detail/cuffs_0009/, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.411, 2015/1/23    
* [Encrypted] cuffs_0039t.zip, ウチはもう、延期できない。 体験版, 我们是不能延期了, 我们已经不能延期了 体验版, https://dlsoft.dmm.co.jp/detail/cuffs_0039/, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.4.0.8, 2021/10/21     
* [Encrypted, and .ks.scn] akbs_0043t.zip, 恋騎士 Purely☆Kiss 体験版, 恋骑士 体验版, https://dlsoft.dmm.co.jp/detail/akbs_0043/, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2011.615, 2011/8/10    
* [Encrypted] akbs_0054t.zip, 聖騎士Melty☆Lovers 体験版, 圣骑士 体验版, https://dlsoft.dmm.co.jp/detail/akbs_0054/, MeltyLovers.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2013.411, 2015/6/24   
* [Unencrypted, but .ks.scn] views_0471t.zip, 杀恋体验版, サツコイ～悠久なる恋の歌～　体験版, satsukoi_trial, https://dlsoft.dmm.co.jp/detail/views_0471/, satsukoi.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 2014/7/21, 1.1.0.2   
* [Encrypted, and .scn] russ_0196t.zip, よめはぴ 〜You make happy！〜　体験版, https://dlsoft.dmm.co.jp/detail/russ_0196/, ymhptry.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2011/6/17, 2.32.2.426   
* [Encrypted] osana_tri.exe, https://www.vogons.org/viewtopic.php?t=53980, 幼なじみは大統領 体験版, osana_trial.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.31.2009.825, 2009/9/9  
* [Encrypted] 115, Fate／hollow ataraxia 汉化 绿色硬盘版, FateFD.exe, FateHA汉化版, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.25.11.909, 创建日期不明 (2011/10/07)  
* [Encrypted] 115, 命运长夜.fate.stay.night.rar, Fate.exe, 汉化版, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32， 2.19.19.806, 2008/8/17   
* [Encrypted, .scn, xp3dec.tpm] 1526miko5005t.zip, 初恋タイムカプセル～幼馴染みとキャッキャうふふ～ 体験版, https://www.dmm.co.jp/mono/pcgame/-/detail/=/cid=1526miko5005/, hatsutime.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.2.426, 2011/1/26   
* (TO BUY) 永不枯萎的世界与终焉之花 - The Rainbow Appears After Flowering Rain     
https://store.steampowered.com/app/3410630/永不枯萎的世界与终焉之花_The_Rainbow_Appears_After_Flowering_Rain/    

## (TODO, Please buy steam games) steam games from Japan
* [Unencrypted?] KamiYaba: Destiny on a Dicey Deadline, KamiYaba, 太依赖咒术的我未来堪忧。  
https://store.steampowered.com/app/1856480/KamiYaba_Destiny_on_a_Dicey_Deadline/  
* [Encrypted] Otome Domain, Otome * Domain, 少女 * 领域  
https://store.steampowered.com/app/2153330/Otome__Domain/  
* [Encrypted] GINKA  
https://store.steampowered.com/app/2536840/GINKA/  
* [Encrypted] Ninki Seiyuu: How to Make a Pop Voice Actress, Ninki Seiyuu, 人气声优的养成方式  
https://store.steampowered.com/app/1777750/Ninki_Seiyuu_How_to_Make_a_Pop_Voice_Actress/  
* [Encrypted] Kinkoi Golden Time, Kinkoi: Golden Time, 金辉恋曲四重奏 -Golden Time-  
https://store.steampowered.com/app/1985260/Kinkoi_Golden_Time/  
* [Unencrypted] Marco And The Galaxy Dragon Demo, 丸子与银河龙 DEMO, マルコと銀河竜 体験版, Marco & The Galaxy Dragon     
https://store.steampowered.com/app/1202540/Marco__The_Galaxy_Dragon/  
* [Encrypted] ATRI -My Dear Moments- Demo  
https://store.steampowered.com/app/1230140/ATRI_My_Dear_Moments/  
* [Encrypted] Saku Saku, Saku Saku: Love Blooms with the Cherry Blossoms  
https://store.steampowered.com/app/691150/Saku_Saku_Love_Blooms_with_the_Cherry_Blossoms/  
* [Encrypted, and .txt.scn] Japanese School Life Demo, JAPANESE SCHOOL LIFE TRIAL    
https://store.steampowered.com/app/555640/Japanese_School_Life/  
* [Unencrypted?] LAMUNATION! -international-  
https://store.steampowered.com/app/1025140/LAMUNATION_international/  
https://whitepowder.jp  
https://www.lovelabjapan.com/en/patches/  
宅在家无事做？Gal厂商制作美少女拼图游戏免费送！  
https://www.ali213.net/news/html/2020-2/485345.html  
https://web.archive.org/web/20200223063552/http://whitepowder.jp/patch/  
https://web.archive.org/web/20210320102233/http://whitepowder.jp/puzzle/  
* [Encrypted] Hana no No ni Saku Utakata no, hananono, 五色浮影绽放于花之海洋 -The Sweet World of The Ephemeral-   
https://store.steampowered.com/app/1944250/Hana_no_No_ni_Saku_Utakata_no/    
https://store.hikarifield.co.jp/shop/hananono    
https://hikarifield.co.jp/hana/    
* [Unencrypted?] ALIA’s CARNIVAL！, 爱丽娅的明日盛典！, 爱丽娅的明日盛典！（ALIA's Carnival!）    
https://store.steampowered.com/app/1094530/ALIAs_CARNIVAL/  
https://store.hikarifield.co.jp/shop/alias_carnival  
https://hikarifield.co.jp/alia/  
* [Encrypted] Alia's Carnival! Flowering Sky, 爱丽娅的明日盛典！Flowering Sky  
https://store.steampowered.com/app/2425410/Alias_Carnival_Flowering_Sky/  
https://store.hikarifield.co.jp/shop/alias_carnival_flowering_sky  
https://hikarifield.co.jp/alia_fs/  
* [Encrypted, and .ks.scn] 千恋＊万花, Senren＊Banka      
https://store.steampowered.com/app/1144400/SenrenBanka/  
https://store.steampowered.com/app/1144400/_/  
https://store.hikarifield.co.jp/shop/senren_banka  
https://hikarifield.co.jp/senren/index.html  
* [Encrypted] Senren＊Banka Trial version, 千恋＊万花 体验版  
https://store.steampowered.com/app/1144400/_/  
* [Unencrypted?] 纸上的魔法使  
https://store.steampowered.com/app/3771230/_/  
```
纸上的魔法使steam版，Shift+F4的调试功能都没关，可以按出来。
不过我试过大部分kirikiri引擎的steam游戏都没办法按出这个调试功能，
可能有某种方法在打包时把这个功能禁用掉 ​​​
```
* [Unencrypted?] 纸上的魔法使 体验版  
https://store.steampowered.com/app/4237510/_/    
https://www.tamamakogaming.com  
https://space.bilibili.com/3546635212687771  
https://space.bilibili.com/3546560407275783  
* [Encrypted, scn unknown with psbfile.dll, original version is NOT Kirikiri] Mashiroiro Symphony HD -Love is Pure White-, MashiroiroSymphonyFHD, 纯白交响曲FHD重制版  
https://store.steampowered.com/app/2737970/Mashiroiro_Symphony_HD_Love_is_Pure_White/  
* [Encrypted, scn unknown with psbfile.dll] Mashiroiro Symphony HD -Sana Edition-, 纯白交响曲FHD纱凪版   
https://store.steampowered.com/app/2737980/Mashiroiro_Symphony_HD_Sana_Edition/  
* [Unencrypted?] Seven Days, Seven Days With You: The Most Precious Memory in Our Lives, 7days：与你共度的七日间 英日版, 与你共度的七日间 英日版, 7days 英日版      
https://store.steampowered.com/app/931560/Seven_Days/    
* [Unencrypted?] Karigurashi Ren'ai: Living on Borrowed Love, 寄宿之恋, 寄恋  
https://store.steampowered.com/app/4204940/Karigurashi_Renai_Living_on_Borrowed_Love/  
* [Unencrypted, but .ks.scn] NEKOPARA Vol.1 Demo, 巧克力与香子兰第1卷DEMO, 猫娘乐园第1卷DEMO   
https://store.steampowered.com/app/333600/NEKOPARA_Vol_1/  
* [Encrypted] D.C. Re:tune, 初音岛re:tune, 初音岛1重制版     
https://store.steampowered.com/app/3287600/DC_Retune/  
* [Unencrypted?] Hold Me Tight All Night, Onii-chan! (属性-通用-语言-简体中文), 哥哥，早起前要一直抱紧我哦！, 妹抱  
https://store.steampowered.com/app/3155290/Hold_Me_Tight_All_Night_Oniichan/  
* [Encrypted] Sickly Days and Summer Traces (属性-通用-语言-简体中文), ド田舎兄妹, 痴情哥哥与病弱妹妹的乡间生活  
https://store.steampowered.com/app/3682050/_/  
https://store.hikarifield.co.jp/shop/sickly_days  
https://jaststore.com/games/hifi002/sickly-days-and-summer-traces  
* [Unencrypted?] 我家恋天使太废柴鸟真～可怕  
https://store.steampowered.com/app/4491980/_/  
* [Encrypted, and .txt.scn] ISLAND DIARY, 无人岛日记, 海岛日记, 小岛日记, (重生萝莉岛，并不是）  
https://store.steampowered.com/app/1559760/Island_Diary/  
https://watakubi.com/islanddiary/    
https://www.ymgal.games/co/article/158867700825718784  
* [Unencrypted? support English and Traditional Chinese text] Your Diary +    
https://store.steampowered.com/app/761700/Your_Diary/   
* [Encrypted, some Unencrypted? and .txt.scn] Letters From a Rainy Day -Oceans and Lace-, ツユチル・レター～海と栞に雨音を～, 梅时露霁书～雨潺海汐间～ 体验版, tsuyuchiru1_trial    
https://store.steampowered.com/app/1637370/梅时露霁书雨潺海汐间/    
http://lily-spinel.com/tsuyuchiru1/  
* [Unencrypted?] 流星 -a wish star-, 流る星 -a wish star-, Nagaruboshi.exe   
https://store.steampowered.com/app/3034450/流星_a_wish_star/      
https://nanacan.babymilk.jp/nagaruboshi/   
(TODO) (package版补丁) 流る星R18修正パッチ0809.zip, (steam版补丁) 流る星R18パッチインストーラー.zip  
* [Unpacked and Unencrypted] She is Mermaid, 青梅竹马是人鱼姬！？, 属性-通用-语言-简体中文, 我的女朋友是人鱼公主      
https://store.steampowered.com/app/869870/She_is_Mermaid/   
```
《青梅竹马是人鱼姬！？》是一款日韩联合开发的视觉小说游戏‌，原版由韩国 TALESSHOP 制作，
日版由贾船代理发行，中文版由 Narrator 代理。‌‌

游戏基本情报
‌剧情设定‌：理科男主人公博人暑假回到故乡，与十年未见的青梅竹马衣音重逢，发现她已变成人鱼，
之后又遇见失忆人鱼少女平坦子和双重人格巫女凛，共度不可思议的暑假。
‌发售时间‌：2014年7月韩版首发，2016年7月日版，2018年9月8日中文版登陆 Steam，
2019年2月28日登上 Nintendo Switch。
‌游戏类型‌：文字冒险/AVG，单人游玩，支持日语、简体中文、繁体中文。
‌角色声优‌：衣音由渊上舞配音，平坦子由洲崎绫配音，凛由景山梨彩配音。‌‌

衍生与评价
‌衍生作品‌：有小说《Mermaid in novel》和音乐专辑《Music Side》，由原班人马制作。
‌整体口碑‌：剧情虽偏经典，但人设、立绘和音乐评价不错，被玩家称为“人外美好的纯爱故事”，
通关约几小时。‌‌
```
```
Shift+F4的调试功能没关
??? tools/win32dialog.dll, tools/win32dialog.tjs  
```

##  (TODO, Please buy steam games) steam games from China  
* [Encrypted?] Memory Oblivion Box, 回忆忘却之匣, mob  
https://store.steampowered.com/app/473460/Memory_Oblivion_Box/
* [Encrypted, open failed] 真恋～寄语枫秋～, True Love ～Confide to the Maple～   
https://store.steampowered.com/app/495990/  
* [Encrypted, open failed] 雾之本境S, Conspiracy Field: Fog Shadow, 雾之本境重制版     
https://store.steampowered.com/app/1339410/
* [Unencrypted? by THE NVL Maker?] 听不到你的话语的我，想要静静聆听你的心 DEMO, I Can't Hear Your Words, So I Want To Listen To Your Heart DEMO  
https://store.steampowered.com/app/2096710/_/    
* [Unencrypted?] 遗忘花园 Oblivious Garden ~Carmina Burana (steam game, I buy it with DLC white day)   
https://store.steampowered.com/app/323490/_Oblivious_Garden_Carmina_Burana/  
* [?, I don't find, maybe in data.xp3(???)] 遗忘花园DLC, Oblivious Garden ~White Day   
https://store.steampowered.com/app/345040/Oblivious_Garden_White_Day/  
* [Unencrypted?, text English, voice Chinese] 赤印plus steam版英文试玩版（**注意，试玩版字幕只有英文但语音是中文**）, Crimson Imprint plus -Nonexistent Christmas- Demo, Chrimson Imprint Plus Ver 1.22E English tiral version  
https://store.steampowered.com/app/740260/Crimson_Imprint_plus_Nonexistent_Christmas/  
* [Unencrypted?, Chinese] steam, Crimson Imprint plus -Nonexistent Christmas-, 赤印plus:不存在的圣诞节steam版, Crimson Imprint Plus | 赤印+ 不存在的圣诞节Ver 1.12          
https://store.steampowered.com/app/740260/Crimson_Imprint_plus_Nonexistent_Christmas/  
* [Unencrypted?] steam, Saint Slaughter X Days, 圣屠十日steam版, 朱红·零 -圣屠十日-, Saint Slaughter X Days 圣屠十日, St. Slaughter X Days | 朱红·零 -圣屠十日- 1.05         
https://store.steampowered.com/app/846670/Saint_Slaughter_X_Days/  
* [Unencrypted? THE NVL Maker 界面模板, support English and Chinese] Leaflet Love Story  
https://store.steampowered.com/app/895220/Leaflet_Love_Story/  
* [Unencrypted?] steam, 夏花的轨迹——A summer promise to forever, Trajectory of summer flower    
https://store.steampowered.com/app/629960/A_summer_promise_to_forever/    
* [Unpacked and Unencrypted, by NVLMaker] moc Demo, 回忆忘却之看板娘 DEMO   
https://store.steampowered.com/app/3691760/_/  

## (TODO, NOT Kirikiri but you can buy steam games to support them) Steam games, their original version or trial demo is Kirikiri Engine, but steam version is NOT Kirikiri Engine  
* [NOT Kirikiri, Unity, tolua.dll] the 9th day:第九日, from China   
https://store.steampowered.com/app/491420/the_9th_day/  
https://the9thday.net/works/w1  
* [NOT Kirikiri] 恋愛0キロメートル, 恋爱0公里, Ren'ai 0 Kilometer, from Japan 
https://store.steampowered.com/app/3588960/Renai_0_Kilometer/  
* [NOT Kirikiri, use Qt5] steam, 叙事曲：难忘的回忆 / Ballade: with Memories  
https://store.steampowered.com/app/1091720/__Ballade_with_Memories/   
* [NOT Kirikiri, use Qt5]  steam, 叙事曲2：星空下的诺言 / Ballade2: the Celestial Promise  
https://store.steampowered.com/app/1080990/2__Ballade2_the_Celestial_Promise/  
* [NOT Kirikiri, but very like] steam, 夏花的轨迹——A summer promise to forever, Trajectory of summer flower Ⅱ  
https://store.steampowered.com/app/2698190/That_summer_of_eternal_eden/  

## (TODO, Please buy steam games) Not tested unencrypted or encrypted (need xp3filter.tjs) Chinese kirikiri2 or kirikiriz games  
* [Encrypted] 雾之本境twisty-destiny, twisty-destiny, (same as 默示version) 雾之本境正式版.iso, (黙示, 默示version) [110723][SP-time]雾之本境 [中文硬盘版+RR3].rar, (雾之本境DEMO) 雾之本境.zip     
NOTE: Only tested with Crass-source.7z txxx=xxx param under windows xp and 雾之本境正式版.iso, don't use old Crass version 0.4.10.1    
```
   《雾之本境》是一款原创游戏，而非商业游戏，制作人分散在全国各地，请不要将她和其他商业游戏作品进行苛刻的比较。
    这个游戏制作时间长达一年多，其中经历了许多困难，我们没有投资，没有做商业宣传。就算这样，有的成员甚至为了制作而放弃
考试，为了团队进度而努力。经过一年的制作，无数昼夜的长期鏖战才有了今天您看到的一款小小的国产游戏。
     请尊重我们的劳动成果。
     请不要在网络中放出游戏下载，制作成盗版，以及破解改造。
     最后，谢谢您给予我们的这份支持，我们会继续努力，制作更多有趣的游戏。 
                                                                              SP-time制作组 主催  小仆         
官方博客：http://blog.sina.com.cn/sptime
官方微博：http://t.sina.com.cn/sptime
官方主页：www.sp-time.com
正式版订购地址：http://sptime.taobao.com
```
* [Unencrypted?] 真恋-寄语枫秋-.rar, with exe, no plugin dlls, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.1.426, 2013/7/28  
* [Unencrypted?] 星月夜EP3_DEMO.rar, 115, krkr.eXe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.28.1.9906, 2007/1/1, (????) same as 【风翼整理】星月夜（体验版）.rar (???)     
游戏收集.txt   
http://xyym2008.blog.163.com/blog/static/594213982010111485934648/   
```
《星月夜~Seven tales in Spiral》EPISODE 3 试玩版使用说明

非常感谢大家下载星月夜EP3的DEMO，希望大家玩得愉快。
星月夜的完整版将预订于2011年5月推出，敬请大家期待。

目前该试玩版中存在着可能导致无法顺利读取存档的BUG，一旦发生，可能需要重新进行游戏。
由于无法找出该BUG发生的原因，因此推荐在关闭占用大量内存的程序之后再进行游戏。

如在游戏过程中发现导致游戏无法进行的BUG，请将问题对话框连同截图一同发到XXXXXX@XXXXXX帮助我们解决问题，星月夜鸣全体工作人员感谢您对我们的协助

最后祝大家新年快乐。
              ——2011.2.4
```
* [Unencrypted?] 星月夜完整版.rar, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.28.1.9906, 2007/1/1 
```
==========================================

    星月夜 ~ Seven Tales in Sprial

==========================================

使用说明：
《星月夜 ~ Seven Tales in Sprial》是一款电子小说型的冒险类游戏。

游戏进程通过鼠标或键盘即可完成。
在游戏过程中会出现选项影响游戏剧情的发展。
在EP3 开阳篇中，会需要玩家完成不同角色的剧情来引发新的剧情。

本游戏软件版权为星月夜鸣工作组所有。
未经授权的情况下，请不要将本游戏上传到互联网上并进行传播。
您的支持，对我们的继续努力是最大的动力。（物质和精神上的）
谢谢！

星月夜鸣工作组 2005~2011
```
* [Encrypted] 虹色旋律～The Melody of Iris～demo2011.exe, 虹色旋律/demo.rar  
* [Unencrypted and unpacked] (第九日, 疑似百度盘上泄露源代码的git版) 9thavg.zip (krkr.exe is TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.30.2.420, 2012/11/20, 简体中文)    
* [Unencrypted] (touchgal, no exe, mobile version, with patch.xp3) 第九日.zip, (第九日试玩版, touchgal, no patch.xp3, 9th-trial - Exe, the9thDay.exe is TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2016/1/11, 2.30.2.420) 3DMGAME_djr.CHS.Green.rar   
第九日-the 9th day-, http://tieba.baidu.com/p/1705158253   
```
3DMGAME_djr.CHS.Green.rar

游戏名称：第九日
英文名称：the 9th day
游戏类型：角色扮演游戏
游戏平台：PC
发售时间：2016年1月12日
游戏制作：第九日制作委员会
游戏发行：第九日制作委员会
官方网站：http://www.the9thday.net/
游戏版本：试玩版v2.0

游戏介绍
一如既往的日常，毫无征兆地迎来了它的终结。
为了救出青梅竹马的少女，高中二年生叶山翔不幸丧生于火海之中。
然而，看似悲剧的终结，却成为了一切的开始……意外发现自己竟能以灵魂状态停留在人世的翔，开始用不同的眼光审视自己生前的过往。

安装信息
1. 解压缩
2. 运行游戏

```
* [Encrypted] 115, [100514][Youth-Bloom]鸑鷟：橘子传 [中文硬盘版+RR3].rar, 默示版, 鸑鷟：橘子传.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.30.2.420, 2010/5/10  
* [Encrypted] 115, [091101][Youth-Bloom]鸑鷟：镜花水月 [中文硬盘版+RR3].rar, 默示版, 鸑鷟：镜花水月.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.30.2.420, 2010/5/10   
```
=====================================================================
鸑鷟：镜花水月 
Youth-Bloom版权所有
=====================================================================

2010年04月19日

*********************************************************************
推荐系统配置：
OS:Windows 98/XP/Vista简体中文版
CPU:PIII667HZ同等或以上性能
CD-ROM
内存:256MB以上 
显卡:支持800X600分辨率 32位色显示
声卡:DirectSound
*********************************************************************
如有疑问，您可以通过以下方式和制作组取得联系
官方网站：http://www.youth-bloom.cn（新版本制作中……汗，这都是第三版了）
论坛专区：http://www.doujingame.cn/bbs/forumdisplay.php?fid=10
百度贴吧：http://tieba.baidu.com/f?kw=%E9%B8%91%E9%B7%9F&fr=tb0_search&ie=utf-8
QQ群：XXXXXXXXX（200人暂满）
电子邮箱：youthbloom sina.com 
Blog：http://blog.sina.com.cn/bloomworks
*********************************************************************
"Windows"是Microsoft Corporation的注册商标
*********************************************************************
程序使用注意：
1.系统初始的问题：
  （1）默认为质量优先，即在雨雪时可能会有延迟，未响应，假死机等情况，请按照自己机器的实际情况决定是否改变为速度优先。
  （2）默认文字速度为中，如想有快速或慢速的阅览速度请自行按说明调整。
  （3）略过模式为普通模式，即仅仅略过已看过的部分。
  （4）重要：默认为自动存档开启，即凡是退出，系统都会自动覆盖auto档位保存。所以切勿使用本存档记录重要信息。

2.关于安装程序，系统的部分问题：
  （1）安装程序在打开时，由于机器性能不同可能会有较大的延迟，请耐心等待，并不要进行多余操作。
  （2）在游戏运行时，打开某些功能时（如设定），由于机器性能不同可能会有较大的延迟，请耐心等待并不要进行多余操作。
  （3）本游戏可能会被部分杀毒软件认为不安全。请无视这些警告，将游戏添加入杀毒软件的可信任列表，通过正常渠道（碟片）获取的本游戏无毒。
*********************************************************************
补丁使用方法：
请将补丁目录中的文件patch.xp3以及鸑鷟：镜花水月.exe复制到游戏根目录下。如果您曾经安装过其他补丁，请将游戏还原至最初版本状态再使用补丁（建议备份）。

*注意*
安装补丁后可能造成少部分游戏中途存档无法正常使用，但结局存档不受影响。
本补丁存在任何问题请联系制作组，我们会尽快尽力解决。
*********************************************************************
内容说明：
本补丁整合了1.08和1.09补丁，并修正了之后发现的一些问题。如无意外，这将是《鸑鷟：镜花水月》的最终版本号。修正内容如下：
  （1）修正了已知的错别字。
  （2）游戏中按R键会报错的问题已经解决。
  （3）修正了翟田的一张头像表情输出错误的问题。
  （4）日期提示的拼写已经改正。
  （5）班长咖啡厅CG细节重绘。
  （6）修正班长线游泳馆CG处会使游戏崩溃的错误。
  （7）主菜单的网站链接已经修正。
*********************************************************************
游戏及补丁内的一切数据所有权皆归Youth-Bloom所有，请勿随便解包或使用。
*********************************************************************
一些补遗：
1.有关初回版纪念卡的使用
对于各种非除错性补丁，官方提供的下载将需要此卡上的帐号密码。
同样的功能也适用于一些周边资源的下载。
以及适用于论坛的一些活动。
我们会逐步开放对应的资源。
每个帐号密码对于每种资源有数量限制（暂定方案），还希望您不要将自己的卡片信息透露给他人。

2.传说中的小册子
这个东西确实是存在计划中的，只不过不会是像想象的那样是充满和谐物（？）的东西。
要说的话，设想上应该是设定集一类的东西，设定的内容承上启下，包括《鸑鷟：摩耶之纱》中的新设定。
另外，既然是设定嘛，那么塑体草稿等类似的东西估计还是会有的，不过不要过分期待就是了。

3.有关CV
考虑到制作周期和大家对天朝CV的接受能力有所不同，没直接运用的《鸑鷟：镜花水月》中。
《橘子传》的FULL VOICE版本正在制作中，如果之后的凡响使我们认为多数人能接受的话，会在《鸑鷟：摩耶之纱》中加入CV。
```
* [Unencrypted?] 鸑鷟：摩耶之纱 女警篇.rar, 鸑鷟：摩耶之纱 女警篇.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.28.1.9906, 2012/12/23  
https://web.archive.org/web/20161024232459/http://youth-bloom.cn/home.php  
https://blog.sina.com.cn/bloomworks  
https://web.archive.org/web/20160801234045/http://youth-bloom.cn/news.php?id=55  
```
原网页：http://www.youth-bloom.cn/news.php?id=55
官网地址：http://www.youth-bloom.cn/download.php?

=====================================================================
鸑鷟：摩耶之纱 女警篇
Youth-Bloom版权所有
=====================================================================

*********************************************************************
游戏及补丁内的一切数据所有权皆归Youth-Bloom所有，请勿随便解包或使用。

如需素材授权，请参看官网素材使用协议：
http://www.youth-bloom.cn/licence/material.html

*********************************************************************

2012年12月24日

*********************************************************************
推荐系统配置：
OS:Windows 98/XP/Vista简体中文版
   部分Win7可能无法正常运行游戏
CPU:PIII667HZ同等或以上性能
内存:256MB以上 
显卡:支持800X600分辨率 32位色显示
声卡:DirectSound
*********************************************************************



如有疑问，您可以通过以下方式和制作组取得联系：
官方网站：http://www.youth-bloom.cn
百度贴吧：http://tieba.baidu.com/f?kw=%E9%B8%91%E9%B7%9F&fr=tb0_search&ie=utf-8
QQ群：XXXXXXXXX
      XXXXXXXXX
      加群请写明入群理由
电子邮箱：youthbloom sina.com 
Blog：http://blog.sina.com.cn/bloomworks



*********************************************************************
"Windows"是Microsoft Corporation的注册商标
*********************************************************************

《鸑鷟：摩耶之纱 女警篇》为免费作品，欢迎转发。转发请注明原帖地址和Youth-Bloom相关联系方式

本作故事发生在《鸑鷟：镜花水月》之后。游戏内提供《鸑鷟：镜花水月》的剧情回顾，前作剧情详情请参见《鸑鷟：镜花水月》本体和番外篇《鸑鷟：橘子传》。

本作为独立故事，与即将发售的《鸑鷟：摩耶之纱》的剧情关系紧密。

*********************************************************************
```
* [Unencrypted?] 鸑鷟：镜花水月 圣诞测试版.rar, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, krkr.eXe, 2.28.1.9906, 2008/12/12
```
你好
   
    首先感谢这位朋友你能支持《鸑鷟》系列游戏，希望你能在体验《鸑鷟》作品中寻找到属于你自己的一份愉悦。同时希望你能体谅和尊重Youth Bloom制作组各位成员的辛苦与努力，支持正版。

    如果对本作品有什么意见建议想发表的话，鸑鷟吧会为你提供一个平台，欢迎喜爱《鸑鷟》的你来到鸑鷟吧~

    如果你已经是鸑鷟吧吧友了，也希望你能常驻鸑鷟吧，继续支持《鸑鷟》。

    鸑鷟吧链接：http://tieba.baidu.com/f?kw=%E9%B8%91%E9%B7%9F&fr=tb0_search&ie=utf-8

    官方QQ群：XXXXXXXXXX  吧友QQ群：XXXXXXXXXX  PS：加入须注明百度ID

                                                                                                              wuyiwesker敬上





Youth-Bloom的《鸑鷟》初版内测终于发布了——:)

关于内测版本的注释：

*初版测试是取自《鸑鷟：序》的剧本前半部分的主要流程的集合，并另起程序制作的版本。

*该程序上有漏洞，在第一个周一的晚上不要用CTRL快进，也不要过快的进行文字浏览，否则可能会造成程序崩溃。

*由于新程序缺少在界面上的美化，所以流程里并没有设置切换天/日时的分隔图。对于集成剧本来说，请时刻注意
 左上的日期的标志变化以方便对剧本的理解。

*由于截取的篇幅问题，该版本会涉及大量用于参展的作品《鸑鷟：序》的素材。为了能够《鸑鷟：序》顺利面世，
 初版内测在组内的讨论下，删除了CG／音乐等一部分素材的使用。

*《鸑鷟：序》正在进行紧张的制作，希望内测版本能为我们带来更多的建议和改进方法，对于每一个愿意花费时
　间帮忙测试的大家，我们都倍感荣幸，所以今后也请多多关照！

关于意见的反馈方法：

制作和意见交流QQ群：XXXXXXXXXX

电子邮件反馈：youthbloom sina.com

Blog留言反馈：http://blog.sina.com.cn/bloomworks

通过画师反馈:http://hi.baidu.com/uu22



再次感谢大家一直以来的支持，今后这些支持也将继续成为我们的动力——Youth-Bloom在此对全体支持过《鸑鷟》，

支持过中国同人游戏发展，以及和我们共同努力的同人团体们，表示深深的敬意！
```
* [Unencrypted? and some files unpacked] 115, [120624][Hollowings]赤印 [中文硬盘版+RR5].rar, 默示版, Crimson Imprint.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.30.2.420, 2007/1/14  
```
赤印 Ver1.01 补丁！

对应版本
Vermeil Prologue 赤印|Crimson Imprint Ver1.00

补丁内容
·修正了3段音声不备的问题！
·修正了一部分误字！

下载地址
http://www.hollowings.com/download

安装说明
将patch.rar解压缩后，将解压后文件夹内容拷贝至游戏根目录（即与运行文件“Crimson Imprint.exe”同一目录）下，替换原文件即可。
补丁成功后游戏程序框体左上角会显示Vermeil Prologue 赤印|Crimson Imprint Ver1.01。
```
* [Encrypted] 115, [120825][SP-time]雪之本境EX [中文硬盘版+RR3].rar, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 雪之本境EX正式版.exe, 2.32.1.426, 2012/9/2
```
==================

雪之本境-解境篇-正式版（1.00）

==================

    感谢您购买SP-time制作组制作的《雪之本境-解境篇-》。
 
    本作为SP-time制作组的第四款游戏。

   《雪之本境-解境篇-》是一款原创游戏，但非商业游戏，制作人分散在全国各地，请不要将她和其他商业游戏作品进行苛刻的比较。

    这个游戏制作时间长达一年多，在没有投资，无法商业宣传的情境下创作完成。大家虽然不在一起，但是却在为了团队进度而努力。经过
一年多的制作，无数昼夜的长期鏖战才有了今天您看到的一款小小的国产游戏。
 
    在写该文章的时候，主催一人还在同时测试解境篇和EX版的后期。而画师也总算进入了梦乡。

    希望大家能尊重我们的劳动成果。

    请不要在网络中放出游戏下载，制作成盗版，以及破解改造。

    我们用热情去制作游戏，希望大家能够喜欢改作。^^

    最后，谢谢您给予我们的这份支持，SP-time制作组会继续努力制作更多有趣的游戏。 

                                                                                                SP-time制作组                                                                                    

-------------------------------------------------
游戏推荐系统配置：

OS：Windows XP/7 简中版
CPU:400MHZ以上
内存:1G以上
硬盘：1.7G剩余空间
分辨率:1280*720 32位色
声卡:集成声卡
------------------------------------------------

制作名单

...
...
...

------------------------------------------------
交流与反馈

官方主页：www.sp-time.com
官方博客：http://blog.sina.com.cn/sptime
官方微博：http://t.sina.com.cn/sptime
玩家QQ群：XXXXXXXXXX
E-mail：sp_time sina.com
正式版订购地址：http://sptime.taobao.com

------------------------------------------------
```
* [Encrypted] 115, [120825][SP-time]雪之本境解境篇 [中文硬盘版+RR3].rar, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 雪之本境解境篇.exe, 2.32.1.426, 2012/9/4  
```
==================

雪之本境-解境篇-正式版（1.00）

==================

    感谢您购买SP-time制作组制作的《雪之本境-解境篇-》。
 
    本作为SP-time制作组的第四款游戏。

   《雪之本境-解境篇-》是一款原创游戏，但非商业游戏，制作人分散在全国各地，请不要将她和其他商业游戏作品进行苛刻的比较。

    这个游戏制作时间长达一年多，在没有投资，无法商业宣传的情境下创作完成。大家虽然不在一起，但是却在为了团队进度而努力。经过
一年多的制作，无数昼夜的长期鏖战才有了今天您看到的一款小小的国产游戏。
 
    在写该文章的时候，主催一人还在同时测试解境篇和EX版的后期。而画师也总算进入了梦乡。

    希望大家能尊重我们的劳动成果。

    请不要在网络中放出游戏下载，制作成盗版，以及破解改造。

    我们用热情去制作游戏，希望大家能够喜欢改作。^^

    最后，谢谢您给予我们的这份支持，SP-time制作组会继续努力制作更多有趣的游戏。 

                                                                                                SP-time制作组                                                                                    

-------------------------------------------------
游戏推荐系统配置：

OS：Windows XP/7 简中版
CPU:400MHZ以上
内存:1G以上
硬盘：1.7G剩余空间
分辨率:1280*720 32位色
声卡:集成声卡
------------------------------------------------

制作名单

...
...
...
------------------------------------------------
交流与反馈

官方主页：www.sp-time.com
官方博客：http://blog.sina.com.cn/sptime
官方微博：http://t.sina.com.cn/sptime
玩家QQ群：XXXXXXXXXX
E-mail：sp_time sina.com
正式版订购地址：http://sptime.taobao.com

------------------------------------------------
```
* [Unencrypted?] 幽冥录II冯家二少, Chronicle of Abyss2for_win.zip, Chronicle of Abyss2.eXe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2015/8/28, 2.30.2.420  
```
TO：阁友
      
      玩得愉快哦~(づ￣3￣)づ╭?～


                             from：三闲阁原创游戏社
```
* [Unencrypted?] 幽冥录1.rar, 幽冥录.eXe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2013/3/23, 2.30.2.420  
* [Encrypted] CLANNAD < 小镇的一天 > (注:仿clannad的同人游戏?), MyCLANNAD.rar (CLANNAD-2009, 2009/5/9, with patch.xp3繁中?), (MyCLANNAD-patch) MCpatch.rar, MyCLANNAD.eXe, （patch rar with MyCLANNAD.tpm), TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.28.1.9906, 2009/5/30, https://code.google.com/archive/p/godxq1986/downloads  
```
这是传说中的帮助文件。

偶作为一个无德无能的小白，这次继续厚着脸皮盗用原作素材。

因为空闲时间不多，偶又比较懒，这次就把右键菜单系统省略掉了……

因为游戏很短，所以这一次的存档条数只有 6 条。

前 5 条是可以随意使用的空白存档位。

第 6 条名为 < 小镇的印记 > ，是系统的自动存档位，每逢新章节自动存档。

游戏一共 3 条线路，分别为：

1.智代篇

2.杏篇

3.春原基情篇 (大雾)

游戏内容基本上以恶搞为主。

本来还想写一些催泪的东西，但是偶发现自己真不是那块料。

游戲默認是簡體中文，繁體用戶把“TC”資料夾下的“patch.xp3”拷貝至游戲程式所在的資料夾下即可。


                                     godxq1986
                                     2009.5.09



这一次做得很简单，应该不会有 BUG 。

如果万分不幸的出现了 BUG ，游戏程序所在的文件夹内应该会生成一个名为 MyCLANNAD.exe.console.log 的日志文件。

请您详细描述 BUG 出现时的情形，并将 MyCLANNAD.exe.console.log 转发给我，以方便补救。

我的 Email : godxq1986 hotmail.com
```
* [Encrypted] SC-MISUZU-3.rar, SC-MISUZU-3-5.rar, TC-MISUZU-3.rar, TC-MISUZU-3-5.rar, 观铃养成计划-DemoIII, 观铃养成计划-DemoIII-patch, 觀鈴養成計畫-DemoIII, 觀鈴養成計畫-DemoIII-patch, , https://code.google.com/archive/p/godxq1986/downloads, MISUZU.exe, 2008/10/3, 1.3.2.0
```

这是帮助文件……囧

其实也没什么好说的，基本操作和同类型游戏一样。

点击鼠标右键或者按下键盘左上角的“Esc”键，可以呼叫出功能菜单。

在功能菜单下，您可以进行历史回顾、属性查看和存档读写等操作。

以上。

                                     godxq1986



《观铃养成计划》DemoIII 具体改进如下：

...

-----------------------------------------------------------------2008.5.30

本程序已通过 卡巴斯基 7.0 和 NOD32 扫描测试，无病毒木马，无恶意捆绑，绿色安全。

本程序在下列操作系统中均测试通过，其他操作系统未作测试。

1.简体中文版 Windows 2000 SP5

2.简体中文版 Windows XP Professional SP2

3.简体中文版 Windows Vista Home Basic SP1

如果出现 BUG ，游戏程序所在的文件夹内应该会生成一个名为 MISUZU.exe.console.log 的日志文件。

请您详细描述 BUG 出现的情形，并将 MISUZU.exe.console.log 转发给我，以便进一步改进。

我的 Email : godxq1986 hotmail.com


------


<版权与免责声明>

1.本作品仅供同人游戏爱好者测试之用，在不对内容作任何修改和删减的情况下可以随意分发，但是您不能以任何方式收取任何费用或用于任何商业目的。

2.关于本作品中所引用的素材，具体说明如下：
  所有人物立绘和大部分背景图片版权归 Key / Visual Art's 所有。
  部分图片来源于网络，版权归原作者所有。
  大部分背景音乐和音效版权归 Key / Visual Art's 所有。
  部分背景音乐和音效来源于网络，版权归原作者所有。
  所有纸牌牌面图案版权归 Microsoft 所有。
  以上所有素材的引用与修改仅作测试和研究用途。

3.本作品的剧本、程序脚本、游戏系统界面美工(包括菜单图片、按钮、边框等)版权由 godxq1986 保留。
  其它所有未在此明确授予的权利均由 godxq1986 保留。

4.本作品的所有文件均已通过 卡巴斯基 7.0 和 NOD32 扫描测试，无病毒木马，无恶意捆绑。

5.由于本作品是免费提供，因此不包含任何使用保证。

6.本声明的最终解释权归 godxq1986 所有。
-----------------------------------------------------------------


---

使用方法：將 patch.xp3 拷貝到游戲程式 MISUZU.EXE 所在的資料夾內即可。

如果安裝成功，運行游戲程式時您將會看到升級的相關提示。

如果您沒有看到升級的相關提示，則說明您沒有將補丁放置到正確的位置。

-----------------------------------------------------------------------

聖誕特典補丁做了如下改進與修正：

1. 重新調整了文字顯示。

2. 修正了部分界面文字層的不合理分配。

3. 設定了日常劇情過程中的牌局難度與觀鈴的功課值的相關性。

4. 修正了紙牌游戲中觀鈴抽牌的一個算法缺陷。

5. 修正了 3 處因多界面切換而引起的 BUG 。

6. 追加了主選單按鈕特效。

7. 增加了視窗縮放功能。

8. 在“幫助”選單中增加了論壇的快捷訪問選項。

9. 補完了 True 路線 7 月 26 日的劇情並追加了《平安夜》小短篇。
```
* [Unencrypted?] 《东周列萌志》2_1.zip, https://natdon.github.io/dongzhou/download.html, DongZhou_DEMO.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.30.2.420, 2012/12/22     
```
--------------------版本资讯--------------------

《东周列萌志》试玩版 v.2.1 2016年7月28日


--------------------版本历程--------------------

v.2.1
更换音乐为原创作品与商用素材、更换音效为商用素材、增加社群网站连结。
更换字体为开源字体、更换按钮、增加800x600解析度、修正全荧幕模式下于特定型号荧幕变形问题。。

v.2.0
增加共通线后半剧情、增加两组CG、增加六种阶段性小结局（儒、墨、道、名、法、Terrible End）。
添加部份场景叙述、改写少许文字、添加存档小标、固定字体、修订程式指令数值、更换询问窗、再制大立绘。


--------------------版权声明--------------------

游戏中剧本、人设、立绘、CG、部份场景、部份介面与部份音乐为离水三尺工作室原创，版权所有；
游戏中其他商用素材，来源表列于后，唯大部分亦经离水三尺工作室修改，二次创作部份版权所有。
本游戏与版权所有素材，请勿挪作他用。


--------------------相关网站--------------------

游戏网站
http://3chistudio.com/dongzhou/

工作室部落格
http://www.3chistudio.com/blog/ 

官方脸书
https://www.facebook.com/3chi.DongZhou/

官方噗浪
http://www.plurk.com/dongzhoulemon/

官方微博
http://weibo.com/sfvie/

官方贴吧
http://tieba.baidu.com/f?ie=utf-8&kw=离水三尺/

欢迎光临！

...
...
...

本游戏使用THE NVL Maker（基于吉里吉里/KAG）制作 http://www.nvlmaker.net/ by 全局变量D

...
...
...

```
* [Unencrypted?] 《东周列萌志：冬至特典》1_1.zip, https://natdon.github.io/dongzhou/download.html, DongZhou_Winter.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.30.2.420, 2012/12/22  
```
--------------------版本资讯--------------------

《东周列萌志：冬至特典》v.1.1 2016年8月5日


--------------------版本历程--------------------

v.1.1
更换音乐为原创作品与商用素材、更换音效为商用素材、增加社群网站连结。
更换字体为开源字体、更换按钮、修正全荧幕模式下于特定型号荧幕变形问题。。


--------------------版权声明--------------------

游戏中剧本、人设、立绘、CG、部份场景、部份介面与部份音乐为离水三尺工作室原创，版权所有；
游戏中其他商用素材，来源表列于后，唯大部分亦经离水三尺工作室修改，二次创作部份版权所有。
本游戏与版权所有素材，请勿挪作他用。


--------------------相关网站--------------------

游戏网站
http://3chistudio.com/dongzhou/

工作室部落格
http://www.3chistudio.com/blog/ 

官方脸书
https://www.facebook.com/3chi.DongZhou/

官方噗浪
http://www.plurk.com/dongzhoulemon/

官方微博
http://weibo.com/sfvie/

官方贴吧
http://tieba.baidu.com/f?ie=utf-8&kw=离水三尺/

欢迎光临！

...
...
...
```
* [Unencrypted?] 東周列萌志/DongZhou_demo_tra.7z, DongZhou.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.30.2.420, 2012/12/22   
```
--------------------版本資訊--------------------

《東周列萌志》試玩版 v.1.0 繁體中文版 2013年5月29日


--------------------版權聲明--------------------

本遊戲僅供免費遊玩，請勿用於商業用途。
遊戲中劇本、人設、立繪、CG、部份場景、部份介面與部份音樂為離水三尺工作室原創，版權所有；
遊戲中使用《軒轅劍》系列配樂，版權屬於作者XXX、XXX、XXX與大宇資訊股份有限公司所有；（經作者同意使用，特此致謝。許可截圖：http://dongzhoulemon.github.io/img/approval.jpg）
遊戲中其他合法免費素材，來源表列於後，唯大部分亦經離水三尺工作室修改，二次創作部份版權所有。
版權所有素材，請勿挪作他用。


--------------------相關網站--------------------

東周列萌志官方網站
http://dongzhoulemon.github.io/

離水三尺工作室官方部落格
http://sfvie.weebly.com/

歡迎光臨！

...
...
...


---

&lt;&lt; 看板訊息 &gt;&gt;

追蹤  回應  熱門看板


首頁 ? 看板 RomanceGame
返回
作者trilvie (Tulpenmanie)
看板RomanceGame
標題[閒聊][試玩]自製全年齡女性向AVG《東周列萌志》
時間Fri May 31 22:30:44 2013

遊戲名稱:       東周列萌志

遊戲類型:       全年齡女性向戀愛冒險遊戲(AVG/ADV)

官方網站:       http://dongzhoulemon.github.io

作者團隊:       http://sfvie.weebly.com  by 離水三尺工作室

遊戲載點:       http://lemon.yllan.org/dl/DongZhou_demo_tra.7z

注意事項:       試玩版包含共通線前半部份，四張CG，一周目約三十分鐘。


遊戲介紹:

東周戰國晚期，來自兩千三百年後的女孩擄得一群智商和容貌都超群的諸子們的芳心……
                                                                          嗎？

女主角莫名穿越到這時的齊國山中小村，
旁人建議她去稷下學宮找陰陽大家鄒衍幫忙，尋求回現代的方法，
但通往國都的關口因冬日大雪封閉，還有一個月才會開啟……

村中旅店住著儒、墨、道、名、法、陰陽六家門徒，雪融後也將前往臨淄。
各型帥哥，各項學說，各種辯論……
她能成功回到現代嗎？或者得到哪位才子的心？


攻略角色:

儒正太：http://tinyurl.com/lmlnr3b
墨兄貴：http://tinyurl.com/k6xamx6
道美男：http://tinyurl.com/mhnfc52
名傲嬌：http://tinyurl.com/m6gsted
法腹黑：http://tinyurl.com/lcd2j5o
陰陽人：http://tinyurl.com/lnq9tg4


哩哩扣扣:

遊戲畫面：http://tinyurl.com/kw26eh5
主題旋律：http://tinyurl.com/ksvkpfl

＊

花費一年多時間做出的試玩版 完整版也會繼續努力下去的
希望大家覺得有趣！ &lt;(_ _)&gt;

--

從你的純真開始

          目睹你的衰微

    而後  重生
```
* [Encrypted, cannot open] gaokao100_demo.exe, 《高考恋爱100天》DEMO语音版, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.1.426, 2014/5/17, gaokao100.exe  
https://tieba.baidu.com/f?kw=高恋一百天    
http://www.gaokaolianai.net/   
https://web.archive.org/web/20200218054435/http://www.gaokaolianai.net/  
```
《高考恋爱100天》DEMO语音版
=====================================
【简单说明】
=====================================
感谢你下载我们的游戏试玩版，
现在的试玩版只有100天的前三十天剧情，
虽然前期剧情变化不多，
但是主要支线剧情的开关，都在这三十天的剧情中。
所以大家可以多玩几次，
看能触发哪些剧情，并且得到哪些道具。

=====================================
【反馈】
=====================================
因为游戏内测人员有限，
所以养成部分的数值只进行了有限的优化。
希望大家能把自己的模拟考成绩、好感度的截图发到讨论版，
也可以在官方微博圈我们的官博娘，
这样我们就可以在正式版中优化数据，让游戏更有挑战性。

=====================================
【配音】
=====================================
这一版的DEMO，主要的角色都加上了语音。


=====================================
【问题】
=====================================
1.无法播放动画。
游戏开始的时候会播放一段简短的动画，
如果无法看到动画，那说明机器上没有对应的解码器。
下载完美解码等播放器可以解决这个问题。
2.杀毒软件报毒。
因为游戏采用了加密的封装方式，部分杀毒软件会报警，
这时候加入白名单，添加信任即可。


=====================================
【正式版】
=====================================
正式版已经发布，请前往官方淘宝店支持我们：
http://bcpc.taobao.com/?v=1




              ——————BY 主催：炒饭




导演：炒饭 
主美术：33
剧本：炒饭 
系统：全局变量D 

...
...
...

制作社团：落叶岛项目组、橘子班

合作社团：ReDreamWorks 

合作网站：http://www.u77.com/
```
* [Encrypted, exe cannot open] 遗忘花园DEMO1.rar, need install, Evening Primrose.exe, one large exe no data.xp3, has patch.xp3, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2010/10/22  
* [Encrypted, exe cannot open] 遗忘花园DEMO2.zip, 遗忘花园：白色情人节, Oblivious Garden.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.30.2.416, 2010/5/21, one large exe no data.xp3  
* [Unencrypted?] 星空不在的梦境.rar, 星空不在的梦境.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.28.1.9906, 2007/1/1  
```
转百度百科
《星空不在的梦境》是幻爵工作室正式发布的第二部作品
游戏实体碟版于2010年3月6、7日（CD5）及2010年3月21日（CC6）发布。网络发布版与PSP版均于2010年5月1日发布。安卓版于2014年12月9日发布，iOS版则处于不定期制作中。
游戏使用KRKR引擎开发，文本长度为16万字（双线）。在CD5上，实体碟售出约200套，这为工作室改善了办公环境
```
* (not good, don't use) [Encrypted] 虹色旋律, HSXL.Green.Edition-ALI213.7z, MOI.exe, (?) TVP(KIRIKIRI) 2 core / Scripting Platform for Win32   
* [Unencrypted?] 苍蓝眼瞳的人偶 v2.0, [178动漫频道]～苍蓝眼瞳的人偶～v2.0.zip, 苍蓝眼瞳的人偶v2.0.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.28.1.9906, 2013/1/1
```
作品介绍

    《苍蓝眼瞳的人偶》是一款由中国大陆原创游戏开发团体-蓝天使制作组内核心成员Ladomu独立开发完成的原创ADV/GALGAME作品，本作为R15悬疑解谜类游戏，游戏内带有比较轻微的猎奇元素。
    作为蓝天使制作组核心成员Ladomu制作的一款全新作品，本作剧情与蓝天使制作组已有的R15悬疑解谜类游戏《刻痕》系列有着截然不同的风格，刻痕系列是偏离正统推理路线，尝试前人没有尝试过的推理和解谜方式。而苍蓝眼瞳的人偶，则是正统的推理剧本，拥有非常严谨并且环环相扣的给力剧情，同时注重线索的提供与谜题的解答。
    《苍蓝眼瞳的人偶》虽然为Ladomu一个人制作的作品，却同时也是蓝天使制作组新作规划和发展中的重要一环，因此本作也可以看成是蓝天使制作组在推出了刻痕系列之后，在R15悬疑解谜类游戏领域的一次崭新尝试。

最新情报
    《苍蓝眼瞳的人偶》续作开发中，敬请期待～
    《苍蓝眼瞳的人偶》全语音PC版本即将由蓝天使制作组制作并推出，敬请期待～

制作人员

策划 - Ladomu 
程序 - Ladomu
剧本 - Ladomu
人设 - Ladomu
立绘 - Ladomu
CG - Ladomu
背景 - 详见游戏结尾
测试 - Ladomu
引擎 - 吉里吉里/KAG
音乐 - 详见游戏结尾
鸣谢 - 水雨月冰璃

《苍蓝眼瞳的人偶》人物介绍

-叶霜音-
主人公的同班同学，性格有些怪异，被周围人孤立，没什么朋友。
无论春夏秋冬都穿着长袖，戴着围巾和手套。身体不太好，经常会请病假回家休息。
---我们彼此不都是没朋友的人吗？

-？？？-
性格胆小的学妹，偶然与主人公相遇，非常胆小怕生。似乎很喜欢看书。
眼神中时常会流露出不安的情感。
---学长………………

-菲莉克斯-
身份不明的金发少女，有着蓝色的眼睛，如同人偶一般。
一直在对学校里发生的案件进行调查。
---哟，你来了啊。

-艾莲-
突然来到这个学校的怪异转校生，刚来到班上便和所有的同学划清了界限。
戴着黑色的手套，喜欢在天台出没。而其真实身份似乎不是那么简单。
---那么，帮我一个小忙吧。

游戏线路：一共有3条路线。
结局总览：5个坏结局，2个普通结局，2个好结局，一个真实结局。
事件CG：30张

制作人：Ladomu（蓝天使制作组）

蓝天使制作组官方微博：
http://e.weibo.com/abworks

蓝天使制作组官方网站：
http://angelsblue.cn

百度刻痕贴吧（苍蓝眼瞳的人偶首发）：
http://tieba.baidu.com/刻痕

(C)opyright 2012 Ladomu./Angels Blue.
```
* [Unencrypted?, one exe] 叙事曲, BalladeLite_Win_1308_HC.zip, BalladeLite_Win_1308.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2013/7/31, 2.28.1.9906
```
https://baike.baidu.com/item/叙事曲/7023758

《叙事曲》是由286studio开发的校园题材AVG游戏，初代作品《叙事曲 CHS for iPhone》于2011年登陆iOS平台，
续作《叙事曲2：星空下的诺言》2019年5月24日登陆Steam平台。游戏以厦门大学和清华大学为原型构建虚构的“朗润大学”，
场景取景自厦门，讲述物理系学生南望在大三暑期返校后，发现与好友文朔（大K）及其女友程可的三人关系发生剧变。
面对陷入悲伤的程可，以及宴会上突然登场的神秘少女若瑜，南望的校园生活迎来了新的转折 [1-2] [4]。

该系列采用全程中文配音，角色设定包含南望、好友文朔（大K）、程可以及神秘少女若瑜等。
开发团队由清华大学、南加州大学等高校成员组成，制作团队成员来自名校 [1-2] [4]。
续作《叙事曲2：星空下的诺言》包含245个场景、138张CG [3] [5]。
初代作品《叙事曲:难忘的回忆》于2019年10月1日移植至Steam，支持繁简中文及云存档功能
```
* [Unencrypted?] 夏花的轨迹（试玩版）.exe, 夏花的轨迹.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.32.1.426, 2017/4/25, https://sorapray.com/download  
```
引自百度百科https://baike.baidu.com/item/夏花的轨迹/57080687：
《夏花的轨迹(A summer promise to forever)》是由SoraPrayer制作并于2017年8月15日发行的一款恋爱养成类电子视觉小说游戏，登陆PC与Mac平台。
游戏讲述了高中生林家俊受父亲委托前往棠下村视察学校，重逢青梅竹马并结识农家女孩。在逐渐融入村庄生活的过程中，林家俊发现了村庄背后隐藏的旧社会恶习，
并试图拯救两位少女。其短篇续作于2025年1月27日发售。
```
* [Unencrypted?] 彼方木棉（试玩版）.exe, 彼方木棉.exe, TVP(KIRIKIRI) 2 core / Scripting Platform for Win32, 2.28.1.9906, 2016/4/19, https://sorapray.com/download  
```
引：https://dl.3dmgame.com/pc/76293.html
《彼方木棉》是一款剧情向的文字冒险游戏。故事中讲述了一对生长在长满木棉花岛屿的兄妹，他们的亲人在一场空难中遇难，只留下他们独自生活。
可是慢慢的他们发现了生活使人与人之间的关系的变化，以及一些不可告人的秘密。

注：吐槽，这背景素材眼熟
```
* [Unencrypted?] Criss Cross, 十字交错的未来, 十字纵横的未来, クリスクロス, 其实不是日文游戏，应该是国产galgame, xxxxxxxx_Criss_Cross.CHS.Green.rar from touch gal, by The NVL Maker, Croiss_Cross.exe, TVP(KIRIKIRI) Z core / Scripting Platform for Win32, 1.2.0.3, tpwin32.exe, 内附制作人信息(image.xp3/完整.png)  
* [Encrypted] 刻痕 -前传 | 绯色的记忆之痕, 实体珍藏版 version 2.01, 有两版, 网上只有安卓版（《绯色的记忆之痕免费版.zip》也是安卓版只不过更大而且是unity）, 如果要kirikiri引擎版可能只能买实体版，但我还没买（考虑中，但我其实不太想买）, 已买, exe报病毒, 绯色的记忆之痕.exe, 绯色的记忆之痕-epver.exe，AngelsEngine by 雪夜之魂, 2.31.2013.411, 原文件名Ex-krkr.exe, 2013/12/28 6:37, 绯色的记忆之痕-实体珍藏版压缩包.rar, 绯色的记忆之痕 实体珍藏版.iso, 绯色的记忆之痕Audio CD.iso.bin      

* ===NOTE, 以下仅记录===
* (TODO, to BUY) steam, Melody of Iris-虹色旋律-(Full Color ver.)  
https://store.steampowered.com/app/737710/  
* projects_20241018.7z

## Links about other Kirikiri and steam games list
* https://github.com/zeas2/Kirikiroid2_patch/issues/16  
* (NOTE, **SOME MAY BE NOT KIRIKIRI**) https://github.com/ryank231231/galpatch_collection/blob/master/docs/galgame-patch-collections.md  
* https://steamgalgame.com  

## How to build for Windows  
* (NOTE: be able to be ignored) WARNING !!! don't download source zip or tar.gz file on github web page, please use git clone to download source files.  
* If you download zip or tar.gz source file from github web page, you should use notepad-- (notepad++ is also ok but not recommended) to batch replace \n with \r\n.  
* You can use notepad--, https://gitee.com/cxasm/notepad--/releases  
* Open project\win32\cocos2d-win32.vs2013.sln with vs2013.  
* Why is it not recommended to use Notepad++ ? I just don't think Notepad++ and my exe should be updated so frequently. 
* Key code (search _MSC_VER): cocos2d-x-3.6\cocos\platform\desktop\CCGLViewImpl-desktop.cpp  

## How to build for Android  
* Modify project\android\console.bat, point to NDK path. Recommended NDK r25 (you can also try NDK r10e)    
* Run project\android\console.bat  
```
::@set PATH=D:\android-ndk-r10e;%PATH%
@set PATH=D:\home\soft\android_studio_sdk\ndk\25.2.9519653;%PATH%
::@set PATH=D:\home\soft\android_studio_sdk\ndk\20.0.5594570;%PATH%
::@set PATH=D:\home\soft\android_studio_sdk\ndk\20.1.5948944;%PATH%
@set NDK_MODULE_PATH=%CD%\..\..\cocos2d-x-3.6\cocos;%CD%\..\..\cocos2d-x-3.6\external;%CD%\..\..\cocos2d-x-3.6
@cmd
```
* Run ndk-build, or ndk-build -j8, or ndk-build NDK_DEBUG=1 V=1.   
* Import, compile and run with Android ADT, see project\android\ .project   
* Or import, compile and run with Android Studio, see project\androidstudio     
* (FIXME) Change android permission toast to dialog, like this
```
Toast.makeText(getApplicationContext(), "You grant write external storage permission. Please restart to continue.", Toast.LENGTH_LONG).show();
```
* (TODO, **Android 13 sdcard permission**) Use LibreraReader Android6.java ACTION_MANAGE_APP_ALL_FILES_ACCESS_PERMISSION for Android 13 and Android 14 external storage permission request  
https://github.com/foobnix/LibreraReader/blob/master/app/src/main/java/com/foobnix/pdf/info/Android6.java  
But this class is not very good, I think it requires some changes  

## (TODO) How to build for Linux (Xubuntu 20.04 64bit, Xubuntu 25.04 64bit)
* (FIXME) Fix initWithRect and setDesignResolutionSize problems
* (FIXME) Two SDL windows, need to remove 'SDL2 joystick capture'
* $ sudo apt update
* $ sudo apt install libpng-dev zlib1g-dev libjpeg-dev libbz2-dev
* $ sudo apt install libsdl2-dev libglfw3-dev libglew-dev libfreetype-dev
* $ make clean
* $ make -j8
* $ make test
* $ ./project/kirikiroid2
* $ make debug

## (TODO) How to build for Linux (Ubuntu 16.04 32bit, require libglfw3-dev support)
* (FIXME) Fix initWithRect and setDesignResolutionSize problems
* (FIXME) Two SDL windows, need to remove 'SDL2 joystick capture'
* $ sudo apt update
* $ sudo apt install libpng-dev zlib1g-dev libjpeg-dev libbz2-dev
* $ sudo apt install libsdl2-dev libglfw3-dev libglew-dev libfreetype6-dev libbz2-dev
* $ make clean
* $ make -j8
* $ make test
* $ ./project/kirikiroid2
* $ make debug

## (TODO) How to build for VisionFive2 Debian RISC-V 64 bit TFCard boot, just -Os
* You need a CPU fan to make sure the CPU temperature is not over 85 degrees, see also https://www.waveshare.net/wiki/VisionFive2   
* Sometimes you may need to cmake external_orangepi5/glfw-3.4.zip (default static .a lib ?) to get external_visionfive2/lib/libglfw3.a, because system's libglfw3.so may be linked to wrong egl and gles2 .so files   
* $ sudo apt update
* $ sudo apt install libpng-dev zlib1g-dev libjpeg-dev libbz2-dev
* $ sudo apt install libsdl2-dev libglfw3-dev libglew-dev libfreetype6-dev libbz2-dev
* $ make -f Makefile.visionfive2 clean
* $ make -f Makefile.visionfive2 -j3
* $ make -f Makefile.visionfive2 test

## (TODO) How to build for BPI-F3 Bianbu 2.0 RISC-V 64 bit eMMC boot, actually almost same as VisionFive2, just -Os
* $ sudo apt update
* $ sudo apt install libpng-dev zlib1g-dev libjpeg-dev libbz2-dev
* $ sudo apt install libsdl2-dev libglfw3-dev libglew-dev libfreetype6-dev libbz2-dev
* $ make -f Makefile.bpif3 clean
* $ make -f Makefile.bpif3 -j3
* $ make -f Makefile.bpif3 test

## (TODO) How to build for macOS old MAC MINI Intel version
* You need to install Xcode and Xcode Command Line Tools (I use macos big sur 11 + xcode 11.7 + Command Line Tools 12)
* $ make -f Makefile.macos clean
* $ make -f Makefile.macos -j8
* $ make -f Makefile.macos test

## (TODO) How to build for msys2, on Windows 11 64bit
* Make sure msys2 dev packages headers are installed to c:/msys64/mingw64/include, otherwise need to modify Makefile.msys2
* Launch MSYS2 MSYS shell
* $ pacman -Sy
* $ pacman -S make
* $ pacman -S mingw-w64-x86_64-gcc
* $ pacman -S mingw-w64-x86_64-make
* $ pacman -S mingw-w64-x86_64-libpng
* $ pacman -S mingw-w64-x86_64-libjpeg
* $ pacman -S mingw-w64-x86_64-libwebp
* $ pacman -S mingw-w64-x86_64-zlib
* $ pacman -S mingw-w64-x86_64-glew
* $ pacman -S mingw-w64-x86_64-glfw
* $ pacman -S mingw-w64-x86_64-gdb
```
mingw64.exe

pacman -Sy
pacman -S make mingw-w64-x86_64-gcc mingw-w64-x86_64-make mingw-w64-x86_64-libpng \
mingw-w64-x86_64-libjpeg mingw-w64-x86_64-libwebp mingw-w64-x86_64-zlib \
mingw-w64-x86_64-glew mingw-w64-x86_64-glfw mingw-w64-x86_64-gdb
```
* $ mingw32-make.exe -f Makefile.msys2 clean
* $ mingw32-make.exe -f Makefile.msys2 -j8
* $ mingw32-make.exe -f Makefile.msys2 test
* (TODO, not tested, unresolved) Error when compiling with msys2's official SDL2  
Consider using SDL2-devel-2.0.3-mingw.tar.gz  
https://github.com/libsdl-org/SDL/releases/download/release-2.32.8/SDL2-devel-2.32.8-mingw.tar.gz  
```
error: '_beginthreadex' undeclared (first use in this function); did you mean 'SDL_beginthread'?
```
* About Error, mingw64: signature from "Christoph Reiter (MSYS2 development key) <reiter.christoph@gmail.com>" is unknown trust  
See also : https://github.com/sandboxie-plus/Sandboxie/issues/3466    
Solve:  
```
rm -r /etc/pacman.d/gnupg/ && pacman-key --init && while ! pacman-key --populate msys2; do continue; done
```
See also https://github.com/weimingtom/FelineSystem2_fork/blob/master/Makefile.msys2#L3  

## Minimum version of Cocos2d-x  
* VS2013 version cocos2d-x 3.6, see   
https://github.com/weimingtom/cocos2dx36_vs2013  
```
cocos2d-x-3.6_hello_v11_migrate_finish.rar  
https://github.com/weimingtom/CrossApp_mingw  
```
* VC6 version cocos2d-x 2.2.6, see  
https://github.com/weimingtom/cocos2dx226_vc6  

## Test Data, and builtin file browser start path   
* https://gitee.com/weimingtom/kirikiroid2_fork/tree/master/test_data/atest3  
* see TVPGetDriverPath (???)  
```
Please Copy atest3 folder to F:\atest3
F: is set in tests\cpp-empty-test\Classes\core\environ\android\AndroidUtils.cpp
Search ret.push_back("F:/");
```
* Setup start folder C: shown when started     
Please copy test folder like atest3 to C:\atest3  
C: is set in src/core/environ/android/AndroidUtils.cpp  
Search ret.push_back("C:/");  
see https://github.com/weimingtom/kirikiroid2lite/blob/master/src/core/environ/android/AndroidUtils.cpp  
```
关于程序启动后开始时，文件浏览器的起始路径（盘符），是修改src\core\environ\android\AndroidUtils.cpp的
std::vector<std::string> TVPGetDriverPath()
方法里面的ret.push_back，例如这样：
std::vector<std::string> TVPGetDriverPath() {
	std::vector<std::string> ret;
	OutputDebugString(L"=========================>TVPGetDriverPath()\n");
	ret.push_back("C:/");
	return ret;
}
```

## VS2013, Windows 7 development environment  
* Visual Studio 2013旗舰版, windowssdk81.rar    
* SDKDDKVer.h: No such file or directory  
Need to install windowssdk81.rar (Windows Kits 8.1)    

## Sound playing function   
* tTJSNI_WaveSoundBuffer::Open  
see src\core\sound\win32\WaveImpl.cpp  
* TVPCreateWaveDecoder   
```
kirikiroid2研究，最近打算重新改这份代码（我非原作者），
把声音功能重新加回去（因为我上次kirikiroid2lite把声音去掉了或者没调通）。
播放声音的后退调用堆栈很深，不过可以猜测到它的大概位置，
例如我断点断在tTJSNI_WaveSoundBuffer::Open这个方法里面
（或者搜索TVPCreateWaveDecoder），当我滑动鼠标到主菜单按钮上，
就会调用这个方法，传入参数storagename是ogg文件名，
至于怎么播放，我后面再研究

kirikiroid2研究。从我在所有try-catch输出日志（我魔改了代码）可以看到抛了C++异常，
然后在VS2013中菜单-异常-把第一列和第二列的断点单选框全部勾上，然后重新进入调试模式，
发现断点断在TVPCreateWaveDecoder这个函数，就是说在tTJSNI_WaveSoundBuffer::Open的开头
TVPEnsurePrimaryBufferPlay找不到ogg的解码器，所以就没办法播放声音了。
为什么要用VS的异常断点呢？因为krkr的代码用了rethrow，所以没办法从日志中清楚看到调用堆栈，
然而第一次触发异常的地方才是最接近于出问题的地方。后续想办法解决，
看能否修改到可以调用到Play和StartPlay方法

search baidupan, libogg, libvorbis
kirikiroid2研究。上次的ogg问题，可以简单加入libogg和libvorbis代码，
我直接就不用VS2013创建子工程了，直接加入到cpp-empty-test工程中。
然后VorbisWaveDecoderCreator和vorbisWaveDecoderCreator相关的代码重新打开即可，
还有VorbisWaveDecoder.cpp（除了opus和opusfile库）。运行的话依旧无法播放ogg声音，
但可以看到Play和StartPlay已经能调用了，
只是我的代码还没填充TVPInitDirectSound和TVPCreateSoundBuffer的实现，
只要找时间补充代码到core\sound\win32\WaveMixer.cpp即可
src\core\sound\VorbisWaveDecoder.cpp
VorbisWaveDecoderCreator
vorbisWaveDecoderCreator
src\core\sound\win32\WaveMixer.cpp
==================>TVPInitDirectSound not imp
==================>TVPCreateSoundBuffer not imp

kirikiroid2研究。关于TVPInitDirectSound和TVPCreateSoundBuffer的实现填充问题，
它本来应该是通过DirectSound实现（DirectX），然后它kirikiroid2原版是通过SDL或者Oboe实现。
对我而言oboe和dsound应该不用考虑了，比较可行应该是SDL或者通过SDL的底层
（例如waveOutWrite，winmm，或者安卓的AudioTrack）去实现播放，
当然我应该是先研究windows版的，但SDL播放声音并不是很熟悉，所以可能要先琢磨较长时间。
至于krkrsdl2是怎么播放声音？它可能也是SDL2，或者可能是通过openal和FAudio之类方法实现播放，
具体以后会深入研究，但我不会用太复杂的写法，勉强能用就算了，可能只保留最简单的实现方法

VideoProject_v2_play_audio_success.7z
https://github.com/rururutan/np2s/blob/master/np2/sdl/win32s/SDLaudio.c

kirikiroid2研究。打算先从SDL2入手研究声音播放。我猜测声音问题（或者说运行原理）应该不会很难，
可能就是格式有区别或者存在转换问题罢了（例如采样率，码率，单声道之类）。
为什么是SDL2而不是SDL1.2呢？因为我发现它用的是SDL_OpenAudioDevice而不是SDL_OpenAudio，
那很有可能它用的是更兼容安卓的SDL2，甚至可能直接用它播放声音都可以，
而不只是拿来转换格式或者采样率

kirikiroid2研究。我的天，我把声音功能弄出来了，代码看得我汗流浃背——
其实kirikiroid2本身已经实现了SDL2声音播放，
只是它弄得很长且复杂——难道是从哪里得到的代码，连ARM特定代码都来了，
用于混音。不过跳过不执行这些看不懂的代码
（src/core/sound/ARM/wavemix_arm.c），在windows下仍然是可以播放的，
具体流程我后面再研究分析

2024-12-21
kirikiroid2研究。我把关于声音部分的修改放到gh上：weimingtom/kirikiroid2lite，
目前的解决办法是用原版的SDL2播放（不是我想出来的，是原版就有的功能），
然后去掉一些可以省略的过程——其实我怀疑SDL2本身就有混音功能，似乎没必要写得那么复杂，不过我不清楚具体细节。
注意kirikiroid2是半开源的，有很多问题，然后我又继续往里面改，所以有更多的问题和bug，
所以这目前没什么实用，而且我也还没有把声音问题的解决用安卓跑通，
现在只是windows版的大概能听到声音和背景音乐罢了，还有非常多的运行期报错。
可能暂时先改到这里，以后再完善安卓端的声音功能

大概把kirikiroid2lite的安卓版的声音输出跑通了
（上一次大修改，未加声音输出的版本是五年前）。当然，
还有别的很多bug，效果如下。我的修改方法是：
把Cocos2dxActivity的基类改成SDLActivity，否则SDL_Init会失败；
把目标平台改成安卓6：targetSdk 23，这样就能在安卓12上访问到sd卡
（不过安卓13以上应该不行，这个问题暂时先不管），
我测试过用ADT和用Android Studio都能编译，
我很快会把两个工程都开源出去

我把kirikiroid2lite的NDK兼容能力从r10e提升到r25的clang
（最新的NDK移除了gcc只保留clang），改得头大，但可以改，
我暂时测试这两个NDK版本。要同时兼容新旧NDK需要修改很多地方，
包括cocos2d-x的代码和kirikiroid2的代码用clang编译都有问题，
还需要分静态库才能链接动态库（NDK的bug，命令行不能太长），
如果是最新版本的NDK好像是不需要考虑拆分出静态库来避免
长命令行bug的，不过我还是拆分了。
这些修改我稍后也会分开开源出去
```
* C:\work\krkr\kirikiroid2lite-master\src\core\sound\win32\WaveImpl.cpp:3065  
void tTJSNI_WaveSoundBuffer::Open(const ttstr & storagename)  
* C:\work\krkr\kirikiroid2lite-master\src\core\sound\win32\WaveMixer.cpp:437   
void TVPInitDirectSound(int freq)  
* C:\work\krkr\kirikiroid2lite-master\src\core\sound\win32\WaveMixer.cpp:424  
static iTVPAudioRenderer *CreateAudioRenderer()  
* C:\work\krkr\kirikiroid2lite-master\src\core\sound\win32\WaveMixer.cpp:405  
bool tTVPAudioRendererSDL::Init() override  
* C:\work\krkr\kirikiroid2lite-master\src\core\sound\win32\WaveImpl.cpp:2998  
void tTJSNI_WaveSoundBuffer::Play()  
* C:\work\krkr\kirikiroid2lite-master\src\core\sound\win32\WaveMixer.cpp:437  
void TVPInitDirectSound(int freq)  
* C:\work\krkr\kirikiroid2lite-master\src\core\sound\win32\WaveImpl.cpp:2926  
void tTJSNI_WaveSoundBuffer::StartPlay()  
* C:\work\krkr\kirikiroid2lite-master\src\core\sound\win32\WaveMixer.cpp:437   
void TVPInitDirectSound(int freq)  
* C:\work\krkr\kirikiroid2lite-master\src\core\sound\win32\WaveMixer.cpp:458    
iTVPSoundBuffer* TVPCreateSoundBuffer(tTVPWaveFormat &fmt, int bufcount)  
* extern "C" void TVPWaveMixer_ASM_Init(FAudioMix **func16, FAudioMix **func32); not used  
see C:\work\krkr\kirikiroid2lite-master\src\core\sound\win32\WaveMixer.cpp:267   
TVPWaveMixer_ASM_Init(_AudioMixS16, _AudioMixF32);    
see C:\work\krkr\kirikiroid2lite-master\src\core\sound\ARM\wavemix_arm.c:98  
void TVPWaveMixer_ASM_Init(FAudioMix **func16, FAudioMix **func32)  
* key code:
```
WaveMixer.cpp:
_playback_id = SDL_OpenAudioDevice(nullptr, false, &_spec, &_spec, SDL_AUDIO_ALLOW_ANY_CHANGE);
SDL_PauseAudioDevice(_playback_id, false);
DoMixAudio(dst, src, samples, vol);
_spec.callback = [](void *p, Uint8 *s, int l) {
((iTVPAudioRenderer*)p)->FillBuffer(s, l);

3 entries:
void TVPInitDirectSound(int freq)
void TVPUninitDirectSound()
iTVPSoundBuffer* TVPCreateSoundBuffer(tTVPWaveFormat &fmt, int bufcount)

//(done) TODO:
//* (done, skip) TVPWaveMixer_ASM_Init not used
//* (done, use pthread_mutex_t/pthread_mutex_init/pthread_mutex_lock/pthread_mutex_unlock) 
//      boost::lock_guard<boost::mutex> not used
//
```

## How to link SDL2 Android  
* krkrsdl2_ndk_v4_run_success.7z  

## SDCard permission check
* If you want to skip permission check, you need to add android:requestLegacyExternalStorage, 
* but not recommended, I use both

## (TODO) Linux Windows Size, if need 640x480, change to USE_APP_WIDTH
* cocos2d-x-3.6/cocos/platform/desktop/CCGLViewImpl-desktop.cpp, see #if 0
```
GLViewImpl* GLViewImpl::create(const std::string& viewName)
{
    auto ret = new (std::nothrow) GLViewImpl;
#if 0 //defined(USE_APP_WIDTH) && defined(USE_APP_HEIGHT)
    if(ret && ret->initWithRect(viewName, Rect(0, 0, USE_APP_WIDTH, USE_APP_HEIGHT), 1)) {
#else      
    if(ret && ret->initWithRect(viewName, Rect(0, 0, 960, 640), 1)) {
    //if(ret && ret->initWithRect(viewName, Rect(0, 0, 640, 480), 1)) {
#endif    
        ret->autorelease();
        return ret;
    }

    return nullptr;
}
```

## macos
* if !defined( _MSC_VER) && !defined(LINUX)  
Widget *cell = dynamic_cast<Widget*>(reader.Load("ui/ListItem.csb"));  
* include <freetype/freetype.h>, make two folders freetype and freetype2 in external_macos
* -I./src/core/external/freetype-2.5.0.1/include, not exists
* adding -Iexternal_macos/include/GLFW
* remove if !defined(_MSC_VER) && !defined(ANDROID) && !defined(LINUX) && !defined(__APPLE__)
* remove defined(ANDROID) || defined(LINUX) || defined(__APPLE__)
* remove !defined(_MSC_VER) && !defined(ANDROID) && !defined(LINUX) && !defined(__APPLE__)
* 1 //defined(__MACOS__)
* cannot be captured because it does not have automatic storage duration
* ./src/core/environ/cocos2d/CustomFileUtils.cpp
* rw |= O_BINARY;
* duplicate symbol 'DeinterleaveApplyingWindow(float**, float const*, float*, int, unsigned long, unsigned long)' in:
*    ./src/core/utils/MathAlgorithms_Default.o
*    ./src/core/sound/MathAlgorithms.o
* duplicate symbol 'InterleaveOverlappingWindow(float*, float const* const*, float*, int, unsigned long, unsigned long)' in:
*    ./src/core/utils/MathAlgorithms_Default.o
*    ./src/core/sound/MathAlgorithms.o
* readlink("/proc/self/exe", this is useless under macos
* check other places: //if (length <= 0) {
* += appPath.substr, need check pos param
* include <OpenGLES/ES2/gl.h>
* if(ret && ret->initWithRect(viewName, Rect(0, 0, 640, 480), 1)) {
* m.MemTotal = 4000 * 1000 * 1024 / 1024;
* include <jerror.h>
* TVPGetMemoryInfo
```
现在我终于可以编译运行macos版的kirikiroid2lite（旧mac mini），
虽然似乎有一些问题，例如我把窗口弄小了，还有游戏屏幕有时候会定住不动，
但其实还能响应鼠标事件的，可能显示有问题。应该基本上大部分计划都完成了，
已经可以新移植到macos和vf2和bpi-f3，这三种新的硬件上，
目标只有ios版还没移植成功（大概要下一年）
```

## TODO, msys2  
* (TODO) Compare to kirikiroid2_fork3   
* (TODO) Check kirikiroid2_fork3 sound impl, src/core/sound/win32/WaveMixer.cpp
* static_assert(sizeof(t.st_size) == 8, "");
* TVPAddAutoSearchArchive(skinpath);
* getcwd(buf, sizeof(buf) / sizeof(buf[0]));
* av_dirname, FIXME: return std::string((char*)FileName.c_str()); not dirname

## TODO
* _spriteFramesAliases.reserve(20);
* define CC_USE_PHYSICS 0 //1
* _data.reserve(capacity);
* std::vector<Node*> findChildren(const Node &node, const std::string &name)
* std::vector<Node*> CC_DLL findChildren(const Node &node, const std::string &name);
* if(ret && ret->initWithRect(viewName, Rect(0, 0, 960, 640), 1)) {
* if CC_USE_TIFF
* if CC_USE_WEBP
* if defined(CC_USE_WIC)
* elif defined(CC_USE_TIFF)
* include "physics/CCPhysicsBody.h", add macro check
* //for EGL/egl.h, and EGL/eglplatform.h, undef Bool
* FIXME: I don't know why crash in cocos2d-x 3.6
* selectedEvent();

## TODO, visionfive2
* (TODO) build with -g0 -O3

## FIXME:
* some cocosstudio files go to here, but not merged    
https://github.com/weimingtom/kirikiroid2-miyoo-a30/tree/master/cocosstudio/kr2  
* android build failed: CallFunc::create([&ui_] {  

## gles and glfw3 test code
* testgles_20241128.tar.gz
* kirikiroid2lite_gles_failed_001.tar.gz and glfw-3.4_gles_failed_001.tar.gz
* https://github.com/nickdesaulniers/opengles2-book
* https://github.com/tsukumijima/libmali-rockchip
* https://github.com/radxa-pkg/rockchip-prebuilt
* https://github.com/lihuang1111/wayland-glesv2-demo

## Build for OrangePi 5
* Sometimes you may need to cmake external_orangepi5/glfw-3.4.zip (default static .a lib ?) to get external_orangepi5/lib/libglfw3.a, because system's libglfw3.so may be linked to wrong egl and gles2 .so files   
* $ sudo apt update
* $ sudo apt install libpng-dev zlib1g-dev libjpeg-dev libbz2-dev
* $ sudo apt install libsdl2-dev libglfw3-dev libglew-dev libfreetype6-dev libbz2-dev
* $ make -f Makefile.orangepi5 clean
* $ make -f Makefile.orangepi5 -j3
* $ make -f Makefile.orangepi52 test

## Build for Arduino UNO Q 4GB RAM 32GB eMMC
* $ sudo apt update
* $ sudo apt install libpng-dev zlib1g-dev libjpeg-dev libbz2-dev
* $ sudo apt install libsdl2-dev libglfw3-dev libglew-dev libfreetype-dev  
(libsdl2-dev with libgles-dev)    
* $ make clean
* $ make -j8
* $ make test

## Planned supported devices  
* Steam Deck LCD version, with GPU driver AMD Custom GPU 0405 (radeonsi, vangogh, LLVM 19.1.7, DRM 3.61, 6.14.0-15-generic) by AMD  
ubuntu-25.04-desktop-amd64.iso, LiveCD mode  
* Intel(R) Core(TM) i3-10100 CPU @ 3.60GHz, GPU driver NVIDIA GeForce RTX 2080/PCIe/SSE2 by NVIDIA Corporation  
ubuntu-25.04-desktop-amd64.iso    
xubuntu-25.04-desktop-amd64.iso  
xubuntu-20.04-desktop-amd64.iso  
* GIGABYTE GB-BACE-3150，N3150, GPU driver Intel HD Graphics 400 by Intel  
ubuntu-25.04-desktop-amd64.iso    
xubuntu-25.04-desktop-amd64.iso  
xubuntu-20.04-desktop-amd64.iso  
* Vision Five2, with GPU GLESv2 driver PowerVR B-Series BXE-4-32 by Imagination Technologies and software GPU driver softpipe (TOO SLOW 1 second per frame)    
starfive-jh7110-202409-SD-minimal-desktop-wayland.img.bz2  
* BPI-F3, need eMMC boot (don't use TF Card boot, bacause it will fail when second boot), with GPU GLESv2 driver PowerVR (PVR) B-Series BXE-2-32 by Imagination Technologies  
titantools_for_windows-2.0.7-Rc.exe  
bianbu-24.04-desktop-k1-v2.0-release-20241021195251.zip   
* BPI-F3, use Armbian noble   
(???) 2024-08-12-Armbian-bpi-SpacemiT_24.5.0-trunk_Bananapif3_noble_legacy_6.1.15_xfce_desktop.img.xz  
* LCPI-H3, a.k.a Orangepi PC Plus, armv7l, with GPU driver Mali400 by Lima, the temperature should not be too high and over 100 degrees     
LCPI-H3_2.2.2_ubuntu_focal_desktop_linux5.4.65.img    
* Radxa Dragon Q6A, QCS6490, aarch64, with GPU driver FD643 by notfreedreno  
radxa-dragon-q6a_noble_kde_t5.output_512.img.xz  
* Orangepi 5, aarch64, official OS with llvmpipe and libmali GLESv2     
Orangepi5_1.2.2_ubuntu_jammy_desktop_xfce_linux5.10.160.7z  
* Orangepi 5, aarch64, ubuntu-rockchip with Panfrost  
ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5.img.xz  
(Joshua-Riek/ubuntu-rockchip, don't use 24.10 because it's not LTS apt update may fail)   
* Orangepi 5, aarch64, Armbian with Panfrost     
Armbian_25.11.1_Orangepi5_noble_current_6.12.58_xfce_desktop.img.xz  
* (TODO) RPI3, Raspberry Pi 3B and CM3    
2020-05-27-raspios-buster-armhf.img  
* (TODO) RPI4, Raspberry Pi 4B and CM4  
2023-05-03-raspios-bullseye-arm64.img   
2023-05-03-raspios-bullseye-armhf.img  
* (TODO) OGA 1.1, ODROID-GO Advance 1.1 black version     
ubuntu-18.04.3-4.4-es-odroid-goA-20200923.img  
* Arduino UNO Q 4GB RAM 32GB eMMC, with GPU driver FD702 by freedreno, the OS is Debian 13 trixie, the desktop environment is Xfce    
