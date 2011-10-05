### SourceCode


    using System;
    using Ntreev.Library;
    using System.Collections.Generic;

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
                public List<int> Numbers { get; set; }
            }
        }
    }


### Usage
    C:\>ConsoleApplication.exe /Numbers "3,5,6"

### Custom Parsing
        
        ....
        using System.Net;
        ....
        
        class Options
        {
            [Parser(typeof(IPAddressListParser))]
            public List<IPAddress> IPs { get; set; }

            [Parser(typeof(PathListParser))]
            public List<string> PathList { get; set; }
        }

        class IPAddressListParser : ListParser
        {
            protected override object OnItemParse(string arg, Type itemType)
            {
                return IPAddress.Parse(arg);
            }
        }

        class PathListParser : ListParser
        {
            protected override string[] SplitArgument(string arg)
            {
                return arg.Split(new char[] { '|', });
            }
        }

### Custom Parsing Usage
    C:\>ConsoleApplication.exe /IPs "255.255.255.0,128.128.128.0" /PathList "d:\license.txt|d:\source.txt"