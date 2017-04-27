# C# Conversion Tools

Thousands of tools are available to convert vb code to C#. These tools vary but there are two main groups of tools. There are tools that convert an entire project, and there are tools that convert a single file or just a slack of text.

From a large amount of research on different conversion tools, each of these seems to have their own problems, and all of them never get it 100% correct. To help counteract this we decided to use more than one conversion tool to help reduce errors and bugs from being created. One full project converter was used, and one single file converted was used. 

For the entire project converter Tangibale software solutions: Instant C# Converter was used. This converted seemed to gain the best results and crate the least amount of buys from many reviews. This piece of software also had a very easy to use interface which allowed a quick conversion. Once the project had been converter we had the Telerik online C# Converter to help if any build errors of bugs were found. 

Although this seemed like a good approach, a problem quickly occurred. The original build.sh and run.sh files could not be used with our C# code as they were meant to run VB code. To work around this, a new C# console project was made using visual studio. Swingame was then integrated into it as the program requires this. Then the converted C# code and the resources were pushed into the new project. With this done the project could be build after a small amount of build errors were fixed.    

   