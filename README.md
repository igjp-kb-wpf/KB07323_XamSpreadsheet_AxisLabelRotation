# XamSpreadsheet チャートの軸ラベルを回転させる

XamSpreadsheet に表示するチャートの、軸ラベルを回転させるサンプルです。
`Workbook` にデータとチャートを作成し、チャートの軸 (`AxisCollection`) の `TickLabels.Rotation` に角度を指定すると、軸ラベルが回転します。このサンプルでは 270 度を指定しています。

詳しい解説は、KB 記事「[XamSpreadsheet チャートの軸ラベルを回転させる](https://kb.jp.infragistics.com/?p=7323)」を参照してください。

## ポイント

- [MainWindow.xaml.cs](KB7323_SampleApp1/MainWindow.xaml.cs): `Window_Loaded` で、ワークシートにデータと縦棒グラフ (`ColumnClustered`) を作り、`chart1.AxisCollection.First().TickLabels.Rotation = 270.0` で軸ラベルを回転させています。
- [MainWindow.xaml](KB7323_SampleApp1/MainWindow.xaml): `XamSpreadsheet` に `SpreadsheetChartAdapter` を設定して、チャートを表示できるようにしています。

## 実行方法

Visual Studio でソリューション `KB7323_SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、InfragisticsWPF4 v21.2 (`InfragisticsWPF4.Controls.Grids.XamSpreadsheet.v21.2` など) を参照しています。参照先の Infragistics の DLL は含まれていないため、Infragistics Ultimate UI for WPF をインストールしたうえで、参照を解決してください。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
