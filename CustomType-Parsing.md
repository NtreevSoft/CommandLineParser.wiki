### SourceCode

    using System;
    using Ntreev.Library;
    using System.IO;
    using System.ComponentModel;

    namespace ConsoleApplication
    {
        class Program
        {
            static void Main()
            {
                Options options = new Options();
                CommandLineParser parser = new CommandLineParser();
                if (parser.TryParse(Environment.CommandLine, options) == false)
                {
                    parser.PrintUsage();
                    Environment.Exit(1);
                }
                Environment.Exit(0);
            }

            class Options
            {
                [TypeConverter(typeof(FileInfoTypeConverter))]
                public FileInfo File { get; set; }
            }

            class FileInfoTypeConverter : TypeConverter
            {
                // 문자열에서 파싱을 하는 것이기 때문에 이 타입이 문자열에서 변환할 수 있도록 한다.
                public override bool CanConvertFrom(ITypeDescriptorContext context, Type sourceType)
                {
                    if (sourceType == typeof(string))
                        return true;
                    return base.CanConvertFrom(context, sourceType);
                }

                public override object ConvertFrom(ITypeDescriptorContext context, System.Globalization.CultureInfo culture, object value)
                {
                    FileInfo fileInfo = new FileInfo((string)value);
                    if (fileInfo.Exists == false)
                        return null;
                    return fileInfo;
                }
            }
        }
    }

### Usage
    C:\>ConsoleApplication.exe /File "d:\license.txt"