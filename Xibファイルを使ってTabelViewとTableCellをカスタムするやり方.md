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
  TableViewControllerのViewとFile'sOwnerを結んでdataSourceとdelegateを設定する。
![dataSoruce・delegate](https://github.com/Fumihiro-Yano/UseXibTableViewWiki/wiki/images/TabelView[delegate/datesorce].png)