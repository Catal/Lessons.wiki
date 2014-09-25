### Linux OS一覧<br>
Red Hat Enterprise Linux　CentOS　　　　 Fedora Core　　　MIRACLE LINUX<br>
Momonga Linux　　　　　SUSE LINUX　　 Turbolinux　　　Vine Linux<br>
Debian GNU/Linux　 　　  Ubuntu　　　　 Plamo Linux<br>
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/VM_setup/linux.png)<br>
***
### Linuxセットアップ
開発を行うためにはプログラミングができる環境が必要です。Windowsでもプログラミングができるのですが、やや面倒臭いので今回はLinuxを仮想プラットフォームとして使ってみましょう！今回立ち上げるのはUbuntuです。<br>
1. ISOイメージファイルのダウンロード<br>
以下のサイトより`ubuntu-ja-14.04-desktop-amd64.iso（ISOイメージ）`をダウンロードする。*提供先は任意<br>
http://www.ubuntulinux.jp/download/ja-remix<br>
2. VirtualBoxのインストール<br>
以下のサイトよりVirtualBoxをダウンロードし、インストールする。<br>
https://www.virtualbox.org/wiki/Downloads<br>
3. VirutalBoxを起動して新規作成<br>
 ![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/VM_setup/1.png)<br>
4. 任意の名前を入力　Linux / Ubuntu 64bitを選択<br>
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/VM_setup/2.png)<br>
5. メモリサイズの設定　*1024MB 推奨<br>
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/VM_setup/3.png)<br>
6. `Create a virtual hard drive now`を選択<br>
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/VM_setup/4.png)<br>
7. `VDI`を選択<br>
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/VM_setup/5.png)<br>
8. `Dynamically allocated`を選択<br>
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/VM_setup/6.png)<br>
9. ストレージサイズの設定　*8GB 推奨<br>
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/VM_setup/7.png)<br>
10. 今から、先ほどダウンロードをしたISOイメージファイルをこのVM(Virtual Machine)にぶち込みます<br>
`Storage`の設定<br>
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/VM_setup/8.png)<br>
11. Storage Treeにある`Empty`を選択し、右上のCDのロゴをクリック<br>
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/VM_setup/9.png)<br>
12. `Choose a virtual CD/DVD Disk file`を選択後、先ほどダウンロードした`ubuntu-ja-14.04-desktop-amd64.iso`を選択<br>
okをクリック<br>
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/VM_setup/10.png)<br>
13. 起動しよう！<br>
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/VM_setup/11.png)<br>
14. 後は画面に出てくる流れに沿って設定を行えばUbuntuの環境が構築されるよ！<br>
####完成！
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/VM_setup/ubuntu_complete.png)<br>