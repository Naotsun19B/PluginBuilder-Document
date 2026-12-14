![UE Version](https://img.shields.io/badge/Unreal%20Engine-4.27--5.9-0e1128?logo=unrealengine&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![License: Fab Standard License (Fab EULA)](https://img.shields.io/badge/License-Fab%20Standard%20License%20%28Fab%20EULA%29-blue)](https://www.fab.com/eula)
[![X (formerly Twitter) Follow](https://img.shields.io/twitter/follow/Naotsun_UE?style=social)](https://twitter.com/Naotsun_UE)

# PluginBuilder

![Plugin](https://user-images.githubusercontent.com/51815450/236666641-574dcfbd-9588-4192-87f1-33e13d713e55.png)

<!--ts-->
* [概要](#概要)
* [動作環境](#動作環境)
* [インストール](#インストール)
* [機能と使い方](#機能と使い方)
* [オプション](#オプション)
* [インストール済のエンジンが表示されない場合](#インストール済のエンジンが表示されない場合)
* [ライセンス](#ライセンス)
* [作者](#作者)
* [開発協力](#開発協力)
* [履歴](#履歴)
<!--te-->

## 概要

プラグインを複数のバージョンでビルドしたり、ビルドされたプラグインをマーケットプレイスに提出できる形式の zip ファイルに圧縮する機能を追加します。  

## 動作環境

対象バージョン : UE4.27 ～ 5.9    
対象プラットフォーム : Windows  

## インストール

プロジェクトの Plugins フォルダに [Plugins/PluginBuilder](https://github.com/Naotsun19B/PluginBuilder) フォルダを入れてください。  
または、[マーケットプレイス](https://www.unrealengine.com/marketplace/ja/product/pluginbuilder)からインストールしてください。  
プラグインのインストール後に機能が使用できない場合は、プラグインが有効化されていない可能性がありますので、編集 > プラグイン からプラグインの有効のチェックが入っているかをご確認ください。

## 機能と使い方

エディタの Build メニュー(UE4 では File メニュー)の Package Plugin からこのプラグインの機能を利用できます。  

![BuildPlugin](https://user-images.githubusercontent.com/51815450/236683732-c4e03f0f-4534-4d1e-85bb-be34829dbf7d.png)
![EngineVersions](https://github.com/Naotsun19B/PluginBuilder-Document/assets/51815450/637b6282-d4ee-41a1-a142-511a4abfb8eb)
![TargetPlatforms](https://github.com/Naotsun19B/PluginBuilder-Document/assets/51815450/5f4f654d-b5a9-45cc-bf3e-42564fa0dcf4)
![BuildTargets](https://github.com/Naotsun19B/PluginBuilder-Document/assets/51815450/1052c6f7-54ae-4cbf-8370-18009459e7e0)

| **項目**                      | **項目**                                 | **説明**                                                                                                                                                                     |
|-----------------------------|----------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Run All Steps               |                                        | 設定されたビルド構成に基づいて、ビルド・zip 化・アップロードの全工程を実行します。                                                                                                                                   |
| Individual Steps            | Build Plugin Only                      | zip 作成やクラウドアップロードを行わず、ビルド工程のみを実行します。                                                                                                                                         |
|                             | Zip Plugin Only                        | 再ビルドやアップロードを行わず、既存のビルド出力から zip ファイルを作成します。                                                                                                                                   |
|                             | Upload to Cloud                        | PackagedPlugins フォルダにある既存の zip ファイルをクラウドストレージへアップロードします。                                                                                                                      |
| Build Configuration         | Engine Versions                        | プラグインをビルドするエンジンのバージョンを指定します。                                                                                                                                               |
|                             | No Host Platform                       | ホスト上でエディタープラットフォームのコンパイルを禁止するかどうか。                                                                                                                                         |
|                             | Host Platforms                         | プラグインを構築するホストプラットフォームを指定します。                                                                                                                                               |
|                             | Target Platforms                       | プラグインをビルドするプラットフォームを指定します。                                                                                                                                                 |
|                             | Rocket                                 | Rocket.txt を使用しない古いバージョンを処理するかどうか。                                                                                                                                         |
|                             | Create Sub Folder                      | 出力されるプラグインのフォルダにサブフォルダを作成するかどうか。                                                                                                                                           |
|                             | Strict Includes                        | プラグインコードのヘッダーインクルードを厳密に判断するかどうか。                                                                                                                                           |
|                             | Unversioned                            | ビルドするエンジンのバージョンを.upluginに埋め込むかどうか。                                                                                                                                         |
| Build Target                |                                        | ビルドするプラグインを選択します。                                                                                                                                                          |
| Zip Up Configuration        | Zip Up                                 | ビルド後に必要なファイルのみを含む zip ファイルを作成するかどうか。                                                                                                                                       |
|                             | Output All Zip Files To Single Folder  | zip ファイルを1つのフォルダに入れるかどうか。<br/>false の場合、zip ファイルごとにエンジンごとのフォルダが使用されます。                                                                                                     |
|                             | Keep Binaries Folder                   | zip フォルダにバイナリフォルダを保存するかどうか。<br/>マーケットプレイスへ提出する場合はバイナリフォルダを含めないようにしてください。                                                                                                   |
|                             | Keep .uplugin Properties               | UATから出力する際に削除された.upluginのプロパティを出力後も保持するかどうか。<br/>UATで削除するプロパティの例: IsBetaVersion, IsExperimentalVersion, EnabledByDefault, など。<br/>マーケットプレイスへの提出する場合はUATから出力されたものを使用してください。 |
|                             | Append Engine Version To Zip File Name | 出力する zip ファイル名にエンジンバージョンを付与するかどうか（例: `PluginName1.0.zip` ではなく `PluginName1.0-UE5.9.zip`）。                                                                                   |
|                             | Compression Level                      | ビルドしたプラグインをzipファイルに圧縮する際の圧縮率。                                                                                                                                              |
| Cloud Storage Configuration | Auto Upload Zip Files                  | zip 作成の完了後に自動でクラウドストレージへアップロードするかどうか。                                                                                                                                       |
|                             | Get Share URLs                         | アップロードした各ファイルの共有 URL を取得するかどうか。                                                                                                                                             |
|                             | Conflict Behavior                      | クラウドストレージ上に同名ファイルが存在する場合の挙動（`Replace` / `Rename` / `Fail` / `Ignore`）。                                                                                                      |
| Build Settings...           |                                        | PluginBuilderの設定を開きます。                                                                                                                                                     |
| Cloud Storage Settings...   |                                        | クラウドストレージ（OneDrive 等）の設定を開きます。                                                                                                                                              |

![Packaging](https://user-images.githubusercontent.com/51815450/236683791-a3c05c65-f1de-4ef4-9a60-1652782e0d12.png)

パッケージ化中はビルドの進捗がアウトプットログに出力されます。  
また、エディタ通知上からパッケージ処理のキャンセル及びアウトプットログを開くことができます。  

## オプション

![KeyboardShotcuts](https://github.com/Naotsun19B/PluginBuilder-Document/assets/51815450/df529a90-11ed-4059-8830-1cd33231c458)

「機能と使い方」でご紹介したメニューに対応するショートカットキーはエディタ環境設定のキーボードショートカットから変更できます。  

![Settings](https://github.com/Naotsun19B/PluginBuilder-Document/assets/51815450/87b934f8-b944-4b9f-a1aa-6f306ecbf3fa)

| **カテゴリ**     | **項目**                                                      | **説明**                                                                                         |
|--------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Build Target | Search Only Enabled                                         | 有効なプラグインのみがビルドターゲットのリストに表示されるようにするかどうか。                                                        |
|              | Contains Project Plugins                                    | プロジェクトの plugins フォルダ内のプラグインをビルドターゲットのリストに表示するかどうか。                                             |
|              | Contains Engine Plugins                                     | エンジンの plugins フォルダ内のプラグインをビルドターゲットのリストに表示するかどうか。                                               |
| Output       | Select Output Directory Manually                            | パッケージ化プロセスを開始する前に出力先のディレクトリを選択するかどうか。                                                          |
|              | Output To Build Directory Of Each Project                   | 各プロジェクトの Build ディレクトリを出力ディレクトリとして使用するかどうか。                                                     |
|              | Output Directory Path                                       | パッケージ化されたプラグインが出力されるディレクトリのパス。 　                                                               |
| Misc         | Use Friendly Name                                           | プラグインの出力ファイル、エディタのメニューなどでプラグインの Friendly Name を使用するかどうか。                                       |
|              | Show Only Logs From This Plugin When Package Process Starts | パッケージプロセスの開始時に、このプラグインのログカテゴリのみを表示するように出力ログフィルタを変更するかどうか。<br/>この機能は UE5.1 以降でのみ利用可能です。         |
|               | Stop Packaging Process Immediately                          | パッケージ化中にキャンセルボタンが押されるとすぐにパッケージ化プロセスを停止するかどうか。<br/> !!注意!! プロセスを強制終了するため、UBT からエラーが発生する場合があります。 |
| Cloud Storage | Cloud Storage Provider                                      | パッケージ化したプラグインのアップロードに使用するクラウドストレージプロバイダー（`OneDrive`）。                                           |

### OneDrive 設定

| **カテゴリ**       | **項目**                 | **説明**                                                                           |
|----------------|------------------------|----------------------------------------------------------------------------------|
| Authentication | Client ID              | OneDrive 認証に使用する Azure AD アプリの Client ID。                                         |
|                | Authentication Actions | OneDrive の OAuth2 認証を行うための Sign In / Sign Out ボタン。                                |
|                | User Display Name      | サインイン中の Microsoft アカウントの表示名（読み取り専用）。                                             |
| Upload         | Base Folder Path       | OneDrive 上のアップロード先ベースフォルダパス。空欄の場合はマイファイルの直下にアップロードされます。                           |

## インストール済のエンジンが表示されない場合

エンジンインストール時に何らかの原因でWindowsのレジストリにエンジンの情報が登録されない場合に発生します。  
エンジンを再インストールすることで解消しますが、下記の手順でも修正可能です。  

1. レジストリエディタを開く (Windowsのタスクバーの検索ボックスにて「regedit」で検索)
2. 下記のパスのフォルダを開く
   Computer\HKEY_LOCAL_MACHINE\SOFTWARE\EpicGames\Unreal Engine\
3. インストール済みの他のバージョンのフォルダをコピーして登録したいエンジンバージョンにフォルダ名を変更
4. 名前を変更したフォルダ内のInstalledDirectoryプロパティを登録したいエンジンがインストールされているパスに変更

## ライセンス

ソースコードはGitHubで[MITライセンス](https://ja.wikipedia.org/wiki/MIT_License)として公開しています。  
Fabで配布されるパッケージは [Fab Standard License (Fab EULA)](https://www.fab.com/ja/eula) に基づいて提供されます。  
特に明記がない限り、本リポジトリ内のドキュメントの著作権は © 2022-2026 Naotsun に帰属し、無断転載は禁止です。

## 作者

[Naotsun](https://twitter.com/Naotsun_UE)

## 開発協力

[@RyanDowlingSoka](https://twitter.com/RyanDowlingSoka)
[themorfeus](https://github.com/themorfeus)

## 履歴

- (2026/12/14) v2.0  
  UE5.9に対応しました  
  OneDrive クラウドストレージ連携機能を追加しました（ZIP ファイルの自動アップロード、共有 URL 取得、ファイル名衝突時の挙動設定）  
  各工程を個別に実行できる Individual Steps サブメニュー（Build Plugin Only / Zip Plugin Only / Upload to Cloud）を追加し、Build Plugin を Run All Steps に名称変更しました  
  パッケージ化中の進捗通知を改善しました（タスク種別ごとの進捗表示と実行中タスクの進捗率表示）  
  パッケージ化処理後のエディタ終了時にクラッシュする不具合を修正しました

- (2026/06/18) v1.9  
  UE5.8に対応しました  
  プラグインのzipファイルにConfigフォルダーをコピーする機能を追加しました  
  出力するZIPファイルの名前にエンジンのバージョンを追加する機能を追加しました  
  ビルド中のエディター通知に表示される情報を増やしました  

- (2025/11/13) v1.8  
  UE5.7に対応しました  
  ビルド構成が正しく読み込まれないバグを修正しました  
  インストールされていないプラットフォームが選択できないように修正しました    
  起動時にクラッシュする不具合を修正しました  

- (2025/06/04) v1.7  
  UE5.6に対応しました  
  エディタ環境設定やビルド構成などの設定が正常に保存されない不具合の修正を行いました  
  ビルド構成に関する設定はプロジェクトごとに保存されるように変更しました  
  エンジンバージョンの全ての選択を解除するプリセットのClearを追加しました   

- (2024/12/24) v1.6  
  UE5.5に対応しました  
  TargetPlatformの引数のフォーマットの誤りを修正しました  

- (2024/04/24) v1.5  
  UE5.4に対応しました  
  UE5.3では「Strict Includes」を使用するとエンジンコードでビルドエラーが発生するため、UE5.3でだけ自動で使用しないようにする対応をしました  
  設定項目に「No Host Platform」、「Host Platforms」、「Unversioned」の3つを追加しました  

- (2023/09/07) v1.4  
  UE5.3に対応しました

- (2023/06/26) v1.3  
  エンジンバージョンのプリセットボタンにAllを追加しました  
  ビルド対象のみプロジェクトごとの値を記憶するように変更しました  
  zipファイルへの圧縮処理をUATのZipUtilsを使用して行うように変更しました  

- (2023/05/09) v1.2  
  エディタのツールメニューや出力ディレクトリ名などにプラグインの Friendly Name を使うオプションを追加しました  
  zip ファイルに Binaries を含めるオプションを追加しました  
  全ての zip ファイルを1つのディレクトリに出力するオプションを追加しました  
  .uplugin ファイルのプロパティをエクスポートされたプラグインにコピーするオプションを追加しました  
  パッケージ処理の開始時に出力ログにこのプラグインのログのみを表示するオプションを追加しました (UE5.1 以降でのみ利用可能)  
  エンジンのバージョンのプリセットボタンをツールメニューに追加しました  
  UE5.2に対応しました  

- (2023/05/09) v1.1  
  パッケージ処理でエラーがあっても成功した際のエディタ通知が表示される不具合を修正  

- (2023/05/07) v1.0   
  プラグインを公開
