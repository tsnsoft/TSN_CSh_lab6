# TSN_CSh_lab6
Работа с ini-файлами на C# для Windows в Visual Studio 2022

![srcreenshot](screenshot.png)

Settings.ini
```
[textBox1]
Text=C#
[checkBox1]
Checked=True
[richTextBox1]
Length=5
Lines_0=C# (произносится си шарп) — объектно-ориентированный язык программирования общего назначения. Разработан в 1998—2001 годах группой инженеров компании Microsoft под руководством Андерса Хейлсберга и Скотта Вильтаумота как язык разработки приложений для платформы Microsoft .NET Framework и .NET Core. Впоследствии был стандартизирован как ECMA-334 и ISO/IEC 23270.
Lines_1=
Lines_2=C# относится к семье языков с C-подобным синтаксисом, из них его синтаксис наиболее близок к C++ и Java. Язык имеет статическую типизацию, поддерживает полиморфизм, перегрузку операторов (в том числе операторов явного и неявного приведения типа), делегаты, атрибуты, события, переменные, свойства, обобщённые типы и методы, итераторы, анонимные функции с поддержкой замыканий, LINQ, исключения, комментарии в формате XML.
Lines_3=
Lines_4=Переняв многое от своих предшественников — языков C++, Delphi, Модула, Smalltalk и, в особенности, Java — С#, опираясь на практику их использования, исключает некоторые модели, зарекомендовавшие себя как проблематичные при разработке программных систем, например, C# в отличие от C++ не поддерживает множественное наследование классов (между тем допускается множественная реализация интерфейсов).
```

Form1.cs
```
namespace TSN_CSh_lab6
{
    public partial class Form1 : Form
    {
        public const string FILE_NAME = "Settings.ini"; // Имя файла настроек

        public Form1()
        {
            InitializeComponent();
        }

        // Запись данных из компонент в ini-файл при закрытии формы
        private void Form1_FormClosing(object sender, FormClosingEventArgs e)
        {
            if (checkBox2.Checked)
            {
                new IniFile(FILE_NAME).DeleteFile();
            }
            else
            {
                IniFile MyIni = new(FILE_NAME);
                MyIni.WriteKey("Text", textBox1.Text, "textBox1");
                MyIni.WriteKey("Checked", checkBox1.Checked.ToString(), "checkBox1");
                MyIni.WriteKey("Length", richTextBox1.Lines.Length.ToString(), "richTextBox1");
                for (int i = 0; i < richTextBox1.Lines.Length; i++)
                {
                    MyIni.WriteKey("Lines_" + i.ToString(), richTextBox1.Lines[i], "richTextBox1");
                }
            }
        }

        // Чтение и восстановление данных из ini-файла при загрузке формы
        private void Form1_Load(object sender, EventArgs e)
        {
            var MyIni = new IniFile(FILE_NAME);
            if (MyIni.KeyExists("Text", "textBox1"))
            {
                textBox1.Text = MyIni.ReadKey("Text", "textBox1");
            }
            if (MyIni.KeyExists("Checked", "checkBox1"))
            {
                try
                {
                    checkBox1.Checked = Convert.ToBoolean(MyIni.ReadKey("Checked", "checkBox1"));
                }
                catch (Exception) { }
            }
            if (MyIni.KeyExists("Length", "richTextBox1"))
            {
                try
                {
                    int count = Convert.ToInt32(MyIni.ReadKey("Length", "richTextBox1"));
                    richTextBox1.Clear();
                    for (int i = 0; i < count; i++)
                    {
                        richTextBox1.AppendText(MyIni.ReadKey("Lines_" + i.ToString(), "richTextBox1"));
                        if (i < count - 1)
                        {
                            richTextBox1.AppendText(Environment.NewLine);
                        }
                    }
                }
                catch (Exception ex) { }
            }
        }


    }

}
```
