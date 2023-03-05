## Работа пакета в шаблоне
```csharp

    public class MainWindowViewModel
    {
        public SetValues[] Entries = new SetValues[]
        {
            new SetValues()
            {
                Value = 200,
                Label = "January",
                ValueLabel = "1000000000",
                Color = SKColor.Parse("#266489")
            },
            new SetValues()
            {
                Value = 400,
                Label = "February",
                ValueLabel = "400",
                Color = SKColor.Parse("#68B9C0")
            },
            new SetValues()
            {
                Value = -100,
                Label = "March",
                ValueLabel = "-100",
                Color = SKColor.Parse("#90D585")
            }
        };

        public SetChart[] Charts { get; set; }

        public MainWindowViewModel()
        {
            this.Charts = new SetChart[]
            {
                new Bar() {Entries = this.Entries},
                new Line() {Entries = this.Entries},
                new Donut() {Entries = this.Entries},
                new PCharts() {Entries = this.Entries },
                new Radar() {Entries = this.Entries}
            };
        }
    }
}
```

[Ссылка на рабочий проект](https://github.com/stasnorman/EasyCharts/tree/test_application)