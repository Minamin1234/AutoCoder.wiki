# class `CreateNmspWindow`

***

## 概要
「名前空間」データを作成・編集する為のウィンドウクラス．

## クラス
```cs
public class CreateNmspWindow : Window,IDataEditing
```

## メンバ変数
```cs
public Window WHandler = null;
protected Namespace TargetNmsp = null;
protected Window SubWindow = null;
protected bool _IsEdit = false;
protected int TargetIdx = -1;
public bool IsEdit {get}
```
* `Whandler`はこのウィンドウを所有するウィンドウです。
* `TargetNmsp`は編集対象の「名前空間」データです。
* `SubWindow`はこのウィンドウに登録されているサブウィンドウを格納します。
* `_IsEdit`は編集モードかどうかを格納します．
* `TargetIdx`はリストからのインデックスを格納します．
* `IsEdit`（読み取り専用）は編集モードかどうかのアクセサーです．<br><br>
これらのメンバ変数は`public`にされているパラメータもあるが、いずれもクラス外で操作される事は望まれません。<br>
メンバ関数を介して操作されるべきです。

## メンバ関数
### 初期化関数/オーバーロード
```cs
public CreateNmspWindow() { }
public CreateNmspWindow(Window whandler)
public CreateNmspWindow(Window whandler,Namespace targetnmsp,int targetidx)
public bool Initialize()
```
* `CreateNmspWindow()`は使われる事を想定していません。
* `CreateNmspWindow(Window whandler)`
は新規作成用にウィンドウを初期化し，このウィンドウを所有する`Window`を渡します．
* `CreateNmspWindow(Window whandler,Namespace targetnmsp,int targetidx)`
は編集用にウィンドウを初期化し，このウィンドウを所有する`Window`，
編集対象の`Namespace`データ，データリストのインデックスを渡します．
* `Initialize()`は両方の初期化関数内に含まれ、必ず呼び出されます。

### 実装済みインタフェース`IDataEditing`
```cs
void IDataEditing.SetSubWindow(Window nwindow)
void IDataEditing.ClearSubWindow()
void IDataEditing.CommitNewData(ACObject newData)
void IDataEditing.FinishedEditingData(){}
void IDataEditing.OpenCreateWindow()
void IDataEditing.OpenCreateWindow(ACObject targetdata)
```
* `SetSubWindow(Window nwindow)`は変数`SubWindow`にサブウィンドウを登録を行います。
サブウィンドウの表示は行いません。
* `ClearSubWindow()`は変数`SubWindow`のウィンドウを取り除きます。
これも同様に、ウィンドウの非表示は行いません。
* `CommitNewData(ACObject newData)`は作成/編集用ウィンドウにて、作成された時点で呼ばれ、引数からデータを受け取り、ソースファイル（CurrentFile）に格納する処理を行います。
* `FinishedEditingData()`は編集ウィンドウにて、データの編集が完了した際に呼ばれる関数です。
ここでは、何も処理を行われません。（現状）
* `OpenCreateWindow()`は`Namespace`データ新規作成用にサブウィンドウを開きます。
* `OpenCreateWindow(ACObject targetdata)`は`Namespace`データ編集用にサブウィンドウを開きます。

### 汎用関数
```cs
public void ReLoadListData()
```
* `ReLoadListData()`はリストボックス内のアイテムを再読み込みを行います。
外部からの呼び出しにも対応しています。

### イベント
```cs
private void BClicked(object sender, RoutedEventArgs e)
private void WClosing(object sender, System.ComponentModel.CancelEventArgs e)
```
* `BClicked(object sender, RoutedEventArgs e)`はウィンドウ内のどれかのボタンが押された時に呼ばれるイベント。

* `WClosing(object sender, System.ComponentModel.CancelEventArgs e)`はこのウィンドウが閉じられる時に呼ばれるイベント。

## 具体的なクラスの利用方法
### 利用にあたっての前提条件
* `Whandler`にはインタフェース`IDataEditing`を実装している。
* `MainWindow`には、`SourceFile`クラスを扱い、本クラスに渡す事ができる。

### 名前空間データ作成ウィンドウクラスの初期化