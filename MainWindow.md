# class `MainWindow`

***

## 概要
各種管理ウィンドウの表示、コーディングを行うウィンドウクラス。

## クラス
```cs
public class MainWindow : Window,IDataEditing
```

## メンバ変数
```cs
public Project CurrentProject = new Project();
protected Window SubWindow = null;
public bool HasSubWindow{get;}
```
* `CurrentProject`はこのウィンドウが編集するソースファイルデータです。
* `SubWindow`はこのウィンドウに登録されているサブウィンドウを格納します。
* `HasSubWindow`(読み取り専用)はこのウィンドウが所有するサブウィンドウがあるかどうかを返します。
<br><br>
これらのメンバ変数は`public`にされているパラメータもあるが、いずれもクラス外で操作される事は望まれません。<br>
メンバ関数を介して操作されるべきです。

## メンバ関数
### 初期化関数/オーバーロード
```cs
public MainWindow()
```
* `MainWindow()`は開始時に一番最初に実行されます。

### 実装済みインタフェース`IDataEditing`
```cs
void IDataEditing.SetSubWindow(Window nwindow)
void IDataEditing.ClearSubWindow()
void IDataEditing.CommitNewData(ACObject newData)
void IDataEditing.FinishedEditingData(){}
void IDataEditing.OpenCreateWindow()
void IDataEditing.OpenCreateWindow(ACObject targetdata)
```
* `SetSubWindow(Window nwindow)`は変数`SubWindow`にサブウィンドウの登録を行います。
サブウィンドウの表示は行いません。
* `ClearSubWindow()`は変数`SubWindow`のウィンドウを取り除きます。
これも同様に、ウィンドウの非表示は行いません。
* `CommitNewData(ACObject newData)`、現在は何も定義されていません。
* `FinishedEditingData()`、現在は何も定義されていません。
* `OpenCreateWindow()`、現在は何も定義されていません。
* `OpenCreateWindow(ACObject targetdata)`、現在は何も定義されていません。

### 汎用関数
```cs
public bool OpenNmspMngrWindow()
```
* `OpenNmspMngrWindow()`は「名前空間」データの管理ウィンドウをサブウィンドウとして開きます。

### イベント
```cs
private void B_Clicked(object sender, RoutedEventArgs e)
```
* `B_Clicked(object sender, RoutedEventArgs e)`はウィンドウ内のどれかのボタンが押された時に呼ばれるイベント。


## 具体的なクラスの利用方法
### クラス内で実装されたインタフェースを同様にクラス内でも呼び出す
1. `IDataEditing`型として代入する。<br>
```cs
IDataEditing iself = this;
```
```cs
var iself = (IDataEditing)this;
```

2.代入したパラメータを通して、関数を呼び出す。
```cs
iself.SetSubWindow(new Window());
```
