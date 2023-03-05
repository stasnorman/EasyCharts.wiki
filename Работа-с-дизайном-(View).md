## Работа пакета в шаблоне
```xaml
<Window xmlns="https://github.com/avaloniaui"
        MinWidth="800" MinHeight="800"
        xmlns:charts="clr-namespace:EasyCharts;assembly=EasyCharts"
        Title="easy Charts apllication"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Background="gray"
        x:Class="Avalonia.Microcharts.Example.MainWindow">

        <ItemsControl Items="{Binding Charts}" Margin="0, 0, 20, 20">
            <ItemsControl.ItemsPanel>
                <ItemsPanelTemplate>
                    <UniformGrid Columns="3" Rows="2"/>
                </ItemsPanelTemplate>
            </ItemsControl.ItemsPanel>
            <ItemsControl.ItemTemplate>
                <DataTemplate>
                <charts:GraphProcessing Chart="{Binding}" Margin="10, 10, 10, 10"/>
                </DataTemplate>
            </ItemsControl.ItemTemplate>
        </ItemsControl>

</Window>
```
**Основные тезисы**
1. Указать: xmlns:microcharts="clr-namespace:EasyCharts;assembly=EasyCharts" в атрибутах <Windows>;
2. В теле <DataTemplate> указать ссылку на компонент: <charts:GraphProcessing Chart="{Binding}" Margin="10, 10, 10, 10"/>;

[Ссылка на рабочий проект](https://github.com/stasnorman/EasyCharts/tree/test_application)