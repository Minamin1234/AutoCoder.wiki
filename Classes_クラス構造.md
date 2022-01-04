# クラス構造（予定/現状）

***

## ウィンドウの派生クラス
* メインウィンドウ
```cs
public class MainWindow : Window
```
* マネージャウィンドウ
```cs
public class NmspManagerWindow : Window
```
```cs
public class ClassManagerWindow : Window
```
```cs
public class FunctionManagerWindow : Window
```
```cs
public class VariableManagerWindow : Window
```
* 作成用ウィンドウクラス
```cs
public class CreateNmspWindow : Window
```
```cs
public class CreateClassWindow : Window
```
```cs
public class CreateFncWindow : Window
```
```cs
public class CreateVariableWindow : Window
```

## Objectの派生クラス
* 本プロジェクトでの基底クラス
```cs
public class ACObject
```
`ACObject`の派生クラス <br>
* `Project`
* `SourceFile`
* `Namespace`
* `Class`
* `Function`
* `Variable`

## 独立のクラス/インタフェース
* データ編集・作成用のインタフェースクラス
```cs
public interface IDataEditing
```
* エラー・例外クラス
```cs
public class Error : Expection
```