# カルムのツール置き場

[RDP32 0.3 beta · USB・DVD兼用版とCD版のISO・ソース](https://calme-tools.twinklingoriole4.chatgpt.site/rdp32)

**日本語** · [English](README.en.md) · [配布サイト](https://calme-tools.twinklingoriole4.chatgpt.site/) · [バグ報告・ご意見（公開掲示板）](https://calme-tools.twinklingoriole4.chatgpt.site/feedback)

使いたいツールの行からZIPを選んでください。ツール名を押すと、必要な機器や導入手順、動作確認の範囲を確認できます。作業前にデータのバックアップを取ってください。

## Windows

| ツール・使い方 | 用途・動作条件・注意点 | ZIP |
|---|---|---|
| [Win98SE USB Storage 2026-12-26 r2](https://calme-tools.twinklingoriole4.chatgpt.site/win98se-usb) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=win98se-usb-report.yml) | Win98SE USBストレージ導入キット（開発版）。日本語版Windows 98 SEのPC/AT互換機向け。内部名USB98.EXE。準備用PCにPython 3.10以降。WINUSB方式ではages2001氏の[WINUSB v1.2](https://github.com/ages2001/WINUSB/releases/tag/v1.2)が必要。仮想xHCIのみ確認。要PS/2入力・全体バックアップ。 | [Win98SE-USB-Storage-20261226-r2.zip](Win98SE-USB-Storage-20261226-r2.zip?raw=1) |
| [USB95 RO23 · PC-9821 Xa7e 2027-01-01](https://calme-tools.twinklingoriole4.chatgpt.site/usb95-ro23) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=usb95-ro23-report.yml) | 読み取り専用試験版。日本語Windows 95、VIA VT6212Lの指定PCI構成限定。実機未検証。旧版で本体CFへのコピー中に停止。予備CFと復元可能な実DOSが必要。 | [USB95-PC9821-Xa7e-RO23-20270101.zip](USB95-PC9821-Xa7e-RO23-20270101.zip?raw=1) |
| [USB95 PC/AT 2026-12-26](https://calme-tools.twinklingoriole4.chatgpt.site/usb95) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=usb95-report.yml) | 日本語版Windows 95 OSR2.5のPC/AT互換機向け。ホストにPython 3.10以降と[ages2001氏のWINUSB v1.2](https://github.com/ages2001/WINUSB/releases/tag/v1.2)が必要。仮想OHCIのみ確認、実機未確認。 | [USB95-20261226.zip](USB95-20261226.zip?raw=1) |
| [DOOM95 GDI 2026-12-26](https://calme-tools.twinklingoriole4.chatgpt.site/doom95-gdi) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=doom95-gdi-report.yml) | 日本語版Windows 95 OSR2.5でNew Game後の表示を補うDLL。ゲーム本体とWADは別途必要。ゲームフォルダー専用、既存DLLの上書き禁止。 | [DOOM95-GDI-20261226.zip](DOOM95-GDI-20261226.zip?raw=1) |
| [DOOM95 GDI Source 2026-12-26](https://calme-tools.twinklingoriole4.chatgpt.site/doom95-gdi) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=doom95-gdi-report.yml) | 描画互換DLLのソースとビルド方法。Windows、Python 3、Zig 0.13.0が必要。 | [DOOM95-GDI-20261226-src.zip](DOOM95-GDI-20261226-src.zip?raw=1) |
| [Local Web Transfer 1.0](https://calme-tools.twinklingoriole4.chatgpt.site/local-web-transfer) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=local-web-transfer-report.yml) | Windows＋.NET Framework 4.8以降から、同じIPv4サブネットの古いPCやスマホのブラウザーへ。認証・暗号化がないので信頼できるLAN限定。 | [LocalWebTransfer-v1.0.zip](LocalWebTransfer-v1.0.zip?raw=1) |
| [KeyPort 2.1.0 x64](https://calme-tools.twinklingoriole4.chatgpt.site/keyport) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=keyport-report.yml) | プレビュー版。純正ソフトが使えないキーボードのメールキーなどを再割り当て。共通版は .NET Framework 4.x Full が必要。 | [KeyPort-2.1.0-preview-win-x64.zip](KeyPort-2.1.0-preview-win-x64.zip?raw=1) |
| [KeyPort 2.1.0 x86](https://calme-tools.twinklingoriole4.chatgpt.site/keyport) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=keyport-report.yml) | プレビュー版。32ビットWindows用。XP Professional SP3で動作確認。 | [KeyPort-2.1.0-preview-win-x86.zip](KeyPort-2.1.0-preview-win-x86.zip?raw=1) |
| [KeyPort 2000 x86](https://calme-tools.twinklingoriole4.chatgpt.site/keyport) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=keyport-report.yml) | Windows 2000専用プレビュー版。機能限定、全キーボード共通。.NET不要。 | [KeyPort-2000-preview-x86.zip](KeyPort-2000-preview-x86.zip?raw=1) |
| [KeyPort 2.0.0 x64](https://calme-tools.twinklingoriole4.chatgpt.site/keyport) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=keyport-report.yml) | 旧版。更新前に keys.xml をバックアップ。 | [KeyPort-2.0.0-win-x64.zip](KeyPort-2.0.0-win-x64.zip?raw=1) |
| [Codex Model Switcher 0.4.2](https://calme-tools.twinklingoriole4.chatgpt.site/switcher) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=switcher-report.yml) | Windows 11 x64のCodexでOpenAIとLM Studioを切り替え。会話の送信先を確認し、モデル設定はPCの性能に合わせてください。 | [CodexModelSwitcher-0.4.2-windows-x64.zip](CodexModelSwitcher-0.4.2-windows-x64.zip?raw=1) |
| [XPBench 1.3.1](https://calme-tools.twinklingoriole4.chatgpt.site/xpbench) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=xpbench-report.yml) | 開発版。Windows 11からXP SP3 32ビットの機器やドライバを調査。隔離LANまたはシリアル接続で使用。 | [XPBench-1.3.1-windows.zip](XPBench-1.3.1-windows.zip?raw=1) |
| [XPBench 1.2.0](https://calme-tools.twinklingoriole4.chatgpt.site/xpbench) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=xpbench-report.yml) | 従来版も開発中。[1.2.0の手引き](https://calme-tools.twinklingoriole4.chatgpt.site/xpbench-guide) | [XPBench-1.2.0-windows.zip](XPBench-1.2.0-windows.zip?raw=1) |

## PC-98・フロッピーディスク

| ツール・使い方 | 用途・動作条件・注意点 | ZIP |
|---|---|---|
| [PC-98 DOS Pack 2026-12-24](https://calme-tools.twinklingoriole4.chatgpt.site/dos-pack) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=dos-pack-report.yml) | Xa7e向け。転送・メモリ節約・USB98・PCI診断を新規フォルダーへ展開しSTART-HERE.mdを参照。 | [PC98-DOS-Pack-20261224.zip](PC98-DOS-Pack-20261224.zip?raw=1) |
| [DOS Memory Kit](https://calme-tools.twinklingoriole4.chatgpt.site/dos-pack) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=dos-memory-report.yml) | Xa7eのNEC版MS-DOS 6.20専用。次の1回だけ軽量起動。起動設定を退避し、LAN用設定と併用しないでください。 | [PC98-DOS-Memory-20261224.zip](PC98-DOS-Memory-20261224.zip?raw=1) |
| [DOOM98 0.3 alpha](https://calme-tools.twinklingoriole4.chatgpt.site/doom98) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=doom98-report.yml) | PC-9821実DOS向け。IWAD選択・FM音源のMIDI再生に対応。ゲームデータは別途必要。DOSBox-Xで77マップを初期化。製品版データと実機は未確認。 | [DOOM98-0.3-PC9821.zip](DOOM98-0.3-PC9821.zip?raw=1) |
| [DOOM98 0.2 alpha（旧版 / previous）](https://calme-tools.twinklingoriole4.chatgpt.site/doom98) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=doom98-report.yml) | PC-9821向け非公式移植。実DOS、PEGC、XMS、別途シェアウェア版1.9のDOOM1.WADが必要。ソース同梱。 | [DOOM98-0.2-PC9821.zip](DOOM98-0.2-PC9821.zip?raw=1) |
| [Disk Converter / FI98](https://calme-tools.twinklingoriole4.chatgpt.site/disk-converter) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=disk-converter-report.yml) | WindowsでD88・FDIをIMGに変換。PC-98の内蔵FDDへの書き戻しは対象FDを初期化します。通常2HDで読み戻しエラーの記録あり。 | [PC98-Tools.zip](PC98-Tools.zip?raw=1) |
| [Format2HD GUI](https://calme-tools.twinklingoriole4.chatgpt.site/format2hd) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=format2hd-report.yml) | Windows x86/x64と対応FDD用。D88・FDIは事前にIMGに変換。RAWでもファイル指定時は書き込むので注意。 | [Format2HD-GUI-20261213.zip](Format2HD-GUI-20261213.zip?raw=1) |
| [PC98-Transfer / X95 2026-12-29](https://calme-tools.twinklingoriole4.chatgpt.site/98bridge) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=98bridge-report.yml) | 98Bridge非公式拡張版のシリアル転送部分。Windows 11からPC-98のDOS・Windows 95へ直結。LAN試験版もシリアル接続必須。通常は Allow Win EXE をオフに。 | [98Bridge-Serial-Addons-20261229.zip](98Bridge-Serial-Addons-20261229.zip?raw=1) |
| [N16 / PC-9801-104 2026-12-29](https://calme-tools.twinklingoriole4.chatgpt.site/98bridge) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=n16-report.yml) | 任意追加・実験版。特定構成のXa7eでのみ試験。利用条件を確認した手持ちのNIBPNP.VXDが必要。ドライバー本体は含みません。 | [PC9801-104-Win95-N16-20261229.zip](PC9801-104-Win95-N16-20261229.zip?raw=1) |
| [DOS AGENT CRC32 2026-12-29](https://calme-tools.twinklingoriole4.chatgpt.site/dos-pack) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=dos-crc32-report.yml) | 実DOS側のサイズとCRC32をシリアルで照合。必ず別フォルダーで使用。 | [DOS-AGENT-CRC32-20261229.zip](DOS-AGENT-CRC32-20261229.zip?raw=1) |
| [Xa7e Windows](https://calme-tools.twinklingoriole4.chatgpt.site/xa7e-windows) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=xa7e-windows-report.yml) | PC-9821 Xa7eでWindows 3.1 / 95導入後に画面やLANを設定。 | [PC98-Windows-Config-20261213.zip](PC98-Windows-Config-20261213.zip?raw=1) |
| [PCIPROBE / PCIREP](https://calme-tools.twinklingoriole4.chatgpt.site/pci-probe) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=pci-probe-report.yml) | DOSでPCI IDを調べ、USBカードの種類を確認。 | [PC98-Diagnostics-20261213.zip](PC98-Diagnostics-20261213.zip?raw=1) |
| [USB98 VIA VT6212L](https://calme-tools.twinklingoriole4.chatgpt.site/usb98-via) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=usb98-via-report.yml) | 開発版。Xa7e＋NEC MS-DOS 6.20でUSBメモリやデータCDを読み取り。 | [USB98-Xa7e-DOS62-20261213.zip](USB98-Xa7e-DOS62-20261213.zip?raw=1) |
| [USB98 NEC OHCI](https://calme-tools.twinklingoriole4.chatgpt.site/usb98-ohci) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=usb98-ohci-report.yml) | 実験版。NEC MS-DOS 6.2、PCI ID 1033:0035向け。実機動作未確認。 | [USB98-OHCI-preview.zip](USB98-OHCI-preview.zip?raw=1) |

## 車両診断ソフトの設定

| ツール・使い方 | 用途・動作条件・注意点 | ZIP |
|---|---|---|
| [MVCI-HC](https://calme-tools.twinklingoriole4.chatgpt.site/mvci) · [動作・バグ報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=mvci-report.yml) | Windows 10 / 11 x64で旧Honda HDS PC 2.018.013.USEのJ2534接続先を設定。HDS本体と機器付属メディアは別途必要。 | [MVCI-HC-HDS218-Win10-11-x64-Public.zip](MVCI-HC-HDS218-Win10-11-x64-Public.zip?raw=1) |

## 動作報告とバグ報告

一覧の各ツール名の横にある「動作・バグ報告」から専用フォームを開けます。成功例も歓迎します。投稿は公開されます。個人情報、認証情報、接続先は伏せてください。危険な操作の再現は不要です。確認や返信は保証できません。[フォーム一覧・公開掲示板](https://calme-tools.twinklingoriole4.chatgpt.site/feedback#github-forms)

## USB98の開発・実機テストにご協力ください

GitHub Issuesで[VIA版の報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=usb98-via-report.yml)・[OHCI版の報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=usb98-ohci-report.yml)と[改造版の提供](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=usb98-port.md)を受け付けています。公開掲示板も引き続き利用できます。

VIA VT6212L以外のボードでドライバを開発・検証し、配布用ZIPにまとめてくださる方を募集しています。[UHCI向け](https://calme-tools.twinklingoriole4.chatgpt.site/usb98-via#contribute)・[OHCI向け](https://calme-tools.twinklingoriole4.chatgpt.site/usb98-ohci#contribute)の募集内容をご覧ください。ドライバ、ソースか差分、導入・復旧手順、機種・PCI ID・試験結果、原作者表記と再配布条件を添え、Issueまたは[公開掲示板](https://calme-tools.twinklingoriole4.chatgpt.site/feedback)で公開先URLをお知らせください。個人情報や再配布できないファイルは含めないでください。動作しなかった場合の報告も歓迎します。確認・返信・掲載は保証しません。

## [RDP32 0.3 beta · 32ビットPC向けLinux](https://calme-tools.twinklingoriole4.chatgpt.site/rdp32)

[GitHub Issuesで実機の動作・バグを報告](https://github.com/Calme-Tools-GE6/calme-tools/issues/new?template=rdp32-hardware.yml) ／ [ログイン不要の公開掲示板](https://calme-tools.twinklingoriole4.chatgpt.site/feedback?tool=rdp32)

起動だけの確認や、動かなかった場合も歓迎します。機種名・CPU・メモリ・RDP32の版・起動方法と結果・Wi-Fiの認識・RDP接続の可否をお知らせください。どちらも公開されます。接続先、認証情報、SSID、IP・MACアドレス、製造番号は載せないでください。確認や返信は保証しません。

古いノートPCを日本語リモートデスクトップ端末にします。従来BIOSとSSE2対応CPU向け。UEFI専用機とSecure Bootには非対応です。設定を持ち歩く場合は2 GB以上のUSBを使い、[Rufus](https://rufus.ie/ja/)のDDイメージモードで書き込みます。DVD-RにはUSBと同じ1 GiBのISOを、650 MBまたは700 MBのCD-Rには別の512 MiBのISOをディスクイメージとして書き込みます。DVD・CD起動時の設定と追加機能は電源を切ると消えます。

**旧USB専用版と版番号・ファイル名が同じです。** 兼用ISOのSHA-256は `be690c21aa411735d44817afa8eac7aa346920c0fb5e4ed18fd58506bd8b9f62` です。対応するビルド用ZIPと照合表もこのリリースから取得してください。初回に接続機能を約25 MB取得します。RDPにはメモリ1 GB以上を推奨します。

**USB作成や内蔵ディスクへのインストールで書き込み先の全データが消えます。** バックアップ後に型番と容量を確認してください。解除キーを保存すると端末を手にした人が資格情報を復元できます。512 MiBの仮想機でUSB・DVD・CDからの起動、導入、HDD単独起動を確認。実機、Wi-Fi、Windowsへのログイン、外部画面は未確認です。

[USB・DVD兼用ISO（1 GiB）](https://github.com/Calme-Tools-GE6/calme-tools/releases/download/rdp32-0.3-beta-usb-dvd/RDP32-0.3-x86.iso) · [CD版ISO（512 MiB）](https://github.com/Calme-Tools-GE6/calme-tools/releases/download/rdp32-0.3-beta-usb-dvd/RDP32-0.3-CD-x86.iso) · [USB・DVD兼用版ビルド用ソース](https://github.com/Calme-Tools-GE6/calme-tools/releases/download/rdp32-0.3-beta-usb-dvd/RDP32-0.3-build.zip) · [CD版ビルド用ソース](https://github.com/Calme-Tools-GE6/calme-tools/releases/download/rdp32-0.3-beta-usb-dvd/RDP32-0.3-CD-build.zip) · [共通上流ソース](https://github.com/Calme-Tools-GE6/calme-tools/releases/download/rdp32-0.3-beta-usb-dvd/RDP32-0.3-upstream-sources.zip) · [ライセンス](https://github.com/Calme-Tools-GE6/calme-tools/releases/download/rdp32-0.3-beta-usb-dvd/LICENSE.txt) · [SHA-256](https://github.com/Calme-Tools-GE6/calme-tools/releases/download/rdp32-0.3-beta-usb-dvd/SHA256SUMS.txt) · [USB用のWindows補助ツール](https://github.com/Calme-Tools-GE6/calme-tools/releases/download/rdp32-0.3-beta-usb-dvd/RDP32-0.3-offline-tools.zip) · [保存用HTML](https://github.com/Calme-Tools-GE6/calme-tools/releases/download/rdp32-0.3-beta-usb-dvd/index.html)

[GitHub Releases](https://github.com/Calme-Tools-GE6/calme-tools/releases/tag/rdp32-0.3-beta-usb-dvd)で9点を公開。各ISOの対応ソースは版別ビルド用ZIPと共通上流ZIPの2点です。保存用HTMLは9点を同じ場所に置いて使います。Alpine Linux 3.25.1 x86を基にカルムが初期RAMディスクを変更し、日本語GUIと保存機能を追加しました。独自GUI・独立スクリプトはMIT、変更後のderived/init全体はGPL-2.0-only、その他は各構成要素の条件に従います。

## USB95 RO23（2027年1月1日・試験版）

[PCI条件と復元手順](https://calme-tools.twinklingoriole4.chatgpt.site/usb95-ro23)を先に確認してください。Xa7e＋VIA VT6212L専用。D:でFAT16メモリ、E:でISO 9660データCDを参照できます。USBマウスと書き込みは非対応です。旧版で本体CFへの約6 MBのコピー中に停止し、強制再起動後にファイルシステムの異常が見つかりました。読み取り専用でもコピー先は保護されません。予備環境で小さなファイルだけを試してください。RO23は模擬試験のみです。PC/AT版や他のUSBドライバーとは併用しないでください。Win16ランタイムの条件はNOTICE.mdとLICENSES/OPEN-WATCOM.txtを参照してください。

## PC-98の転送と照合（2026年12月29日）

- [PC98-Transfer / X95](https://calme-tools.twinklingoriole4.chatgpt.site/98bridge#lan29) はWindows 11から最大1,460バイトずつ20ms間隔で送信できます。12月24日版からは母艦側だけ更新してください。LANは初期値オフ。閉じた信頼できるLANでのみ使用してください。Xa7e＋N16の1台で計61 MiBの6件すべてが一致し、16 MiBを3回送った平均は67.14 KiB/s。TCPタイムアウト4回は自動復帰しました。逆方向の連続大容量転送は未確認です。
- [N16生成キット](https://calme-tools.twinklingoriole4.chatgpt.site/98bridge#n16) は通常の転送には不要です。Xa7e＋PC-9801-104（NEC8061）、I/O 0888h、IRQ12、D0000h～D1FFFh、Windows 95 4.00.950でのみ試験。日本語PC-98版OSR2用NIBPNP.VXD 4.00.951（43,037バイト）とWindows 11上のPython 3.10以降が必要です。以前の試作で停止や例外が発生しました。全体バックアップと復元用実DOSを用意してください。新規環境での手動交換や終了・再起動の反復は未検証です。
- [DOS AGENT CRC32](https://calme-tools.twinklingoriole4.chatgpt.site/dos-pack#crc32) はカルムがPC98Bridgeの通常版とLAN版にFILE_CRC32を追加しました。Python 3.10以降と専用ケーブルを使用します。ネットワークドライバーとV4F3は含みません。12月24日版のDOSツール集・メモリ節約キットは変更なし。起動キットのAGENTを置き換えないでください。

## Windows 98 SE での使い分け

従来のUSB 1.1・2.0環境では[Maximus Decim氏のNUSB 3.3日本語版（保存コピー・EXE）](https://web.archive.org/web/20160717003013id_/http://www.technical-assistance.co.uk/drivers/nusb33j.exe)も選べます。再配布許諾未確認のため本体は別途取得し、準備用PCで `python -B make_usb.py nusb33j.exe nusb NUSB98` を実行します。原本の照合・コピーのみで、OS上の動作は未確認です。日本語版98 SE専用です。Windows 95には使用できません。VirtualBoxのxHCIにはWINUSBを選びます。[導入前の注意](https://calme-tools.twinklingoriole4.chatgpt.site/win98se-usb#nusb)を確認し、重ねて導入しないでください。

## 同梱版と必要なソフト（2026年12月26日）

[Win9x USB + WINUSB](https://github.com/Calme-Tools-GE6/calme-tools/releases/download/offline-tools-20261226-r2/Win9x-USB-Kits-20261226-r2.zip) · [Offline tools](https://github.com/Calme-Tools-GE6/calme-tools/releases/download/offline-tools-20261226-r2/Calme-Offline-Tools-20261226-r2.zip) · [SHA-256](https://github.com/Calme-Tools-GE6/calme-tools/releases/download/offline-tools-20261226-r2/SHA256SUMS.txt)

USB版には開発版2本とWINUSB v1.2原本（GPL v3、ソース入り）、オフライン版にはさらに一部のツールと準備用ソフトを収録しました。START-HERE.txtと個別のライセンスを確認してください。Windows、.NET、ゲームデータは含みません。

[Python](https://www.python.org/downloads/windows/) · [Node.js](https://nodejs.org/en/download) · [.NET Framework](https://dotnet.microsoft.com/download/dotnet-framework) · [7-Zip](https://www.7-zip.org/download.html) · [NASM](https://www.nasm.us/) · [tkinterdnd2](https://pypi.org/project/tkinterdnd2/0.7.0/) · [ツール別の入手先](https://calme-tools.twinklingoriole4.chatgpt.site/guide#requirements)

## ZIPの照合

展開前に [SHA256SUMS.txt](SHA256SUMS.txt) の同名ファイルの値と照合してください。[ブラウザーで照合](https://calme-tools.twinklingoriole4.chatgpt.site/guide#check)するか、PowerShellで次のように確認できます。

```powershell
Get-FileHash -Algorithm SHA256 .\PC98-Tools.zip
```

## 製作者・利用条件

カルム · [@calme_ge6](https://x.com/calme_ge6)。掲示板への投稿は公開されます。製作者による閲覧・返信は保証しません。

USB95の導入補助と設定生成処理、DOOM95描画互換DLLはカルムが作成しました。別途入手するages2001氏のWINUSBはGPL v3です。

DOOM98はid Softwareのlinuxdoom-1.10をカルムが移植しました。エンジンはGPL v2（COPYING.TXT）、DOS/32AはLICENSE.D32に従います。This product uses DOS/32 Advanced DOS Extender technology.

[MITライセンス](LICENSE.txt)はカルムが権利を持つ新規作成部分に限ります。第三者のソフトと派生部分には各配布元の条件が適用されます。各ZIPの同梱文書と[原作者・改造範囲・再配布条件](https://calme-tools.twinklingoriole4.chatgpt.site/guide#origins)をご確認ください。

- NullMagic2氏の98Bridgeをカルムが非公式に拡張し、転送GUIとX95を追加しました。DOS用AGENTと通信処理はyarufu氏の別プロジェクトPC98Bridgeに由来します。FIAGENTもPC98Bridgeがベースです。
- Format2HDはsava氏の原作で、カルムがGUIと起動スクリプトを追加しました。NEC OHCI実験版はリウ氏のUSBMSDの改造版です。VIA版にはJohn H. McCoy氏原作、Jason Hood氏改良のSHSUCDXを同梱しています。

This product includes software developed by the University of California, Berkeley and its contributors.

ツールと付属資料は無保証です。ご自身の責任でご利用ください。導入、使用、使用不能、復元、改変、再配布に伴うデータの消失や機器の故障など、あらゆる損害について、製作者・配布者は法令で認められる範囲で一切の責任を負いません。
