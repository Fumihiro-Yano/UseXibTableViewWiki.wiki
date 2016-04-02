# Xibファイルを使ってTabelViewとTableCellをカスタムするメモ

## やりたいこと

 Xibファイルを用いてTableViewを作りたい


### 手順1
  TableViewControllerを作成。*TableViewクラスのコードの書き方は割愛

### 手順2
  手順1で作成したものと同じ名前でXibファイルを作成(TabelViewController.xib)

### 手順3
  手順1.2と同じようにTableViewCellを作成する

### 手順4
  TableViewController.xibのFile's Ownerのclassを手順1で作成したクラスにする。
  ![TableViewFile'sOwnerClass](https://github.com/Fumihiro-Yano/UseXibTableViewWiki/wiki/images/TableViewFile'sOwnerClass.png)

### 手順5
  TableViewController.xibのViewとFile'sOwnerを結んでdataSourceとdelegateを設定する。
![dataSoruce・delegate](https://github.com/Fumihiro-Yano/UseXibTableViewWiki/wiki/images/delegate_datasource.png)

### 手順6
  TableViewController.xibのIdentity inspectorの設定が画像のようになっていることを確認する。
  ![identity inspector](https://github.com/Fumihiro-Yano/UseXibTableViewWiki/wiki/images/TableViewIdentity inspector.png)

### 手順7
  TableViewCell.xibのCellViewのclassを手順3で作成したクラスにする。
  ![TableViewCell Class](https://github.com/Fumihiro-Yano/UseXibTableViewWiki/wiki/images/TableView_ViewClass.png)

### 手順8
  TableViewController.swifのviewDidLoad()で使うcellの設定。

  viewDidLoad()
```
  self.tableView.registerNib(UINib(nibName: "TestTableViewCell", bundle: nil), forCellReuseIdentifier: "TestTableViewCell")
```

override func tableView(tableView: UITableView, cellForRowAtIndexPath indexPath: NSIndexPath) -> UITableViewCell 
ないでcellのインスタンスを作成する。

```
let cell : TestTableViewCell = tableView.dequeueReusableCellWithIdentifier("TestTableViewCell") as! TestTableViewCell
```

参考：TableViewControllerクラス
![TableViewController](https://github.com/Fumihiro-Yano/UseXibTableViewWiki/wiki/images/TableViewController.png)
