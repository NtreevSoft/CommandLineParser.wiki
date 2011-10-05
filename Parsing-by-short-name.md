### SourceCode
    using System;
    using Ntreev.Library;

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
                [Switch("b")]
                public bool Toggle { get; set; }

                [Switch("i")]
                public int Number { get; set; }
            }
        }
    }

### Usage

    C:\>ConsoleApplication.exe /b /i 3
