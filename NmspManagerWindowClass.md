# class `NmspManagerWindow`

***

## 概要
「名前空間」データを管理する為のウィンドウクラス。

## クラス
```cs
public class NmspManagerWindow : Window,IDataEditing
```

## メンバ変数
```cs
public MainWindow WHander = null;
public SourceFile CurrentFile = null;
protected Window SubWindow = null;
```
* `Whandler`はこのウィンドウを所有するメインウィンドウです。
* `CurrentFile`は編集対象のソースファイルデータです。
* `SubWindow`はこのウィンドウに登録されているサブウィンドウを格納します。<br><br>
これらのメンバ変数は`public`にされているパラメータもあるが、いずれもクラス外で操作される事は望まれません。<br>
メンバ関数を介して操作されるべきです。

## メンバ関数
### 初期化関数/オーバーロード
```cs
public NmspManagerWindow()
public NmspManagerWindow(SourceFile TargetFile,MainWindow whandler)
public bool Initialize()
```
* `NmspManagerWindow()`は使われる事を想定していません。
* `NmspManagerWindow(SourceFile TargetFile,MainWindow whandler)`
は編集対象のソースファイルデータを渡し、所有するウィンドウ（＝`MainWindow`）を渡します。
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