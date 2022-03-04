Windows may need additional dependencies to install the default requirements that come with brand new Equipment projects

## Missing `geos_c.dll`

If you get a warning complaining about missing the `geos_c.dll` file, there are 2 options:

- If you do not need Neo4J on your project, you can delete it from your `requirements.txt` file and run `pip install -r requirements.txt`
- If you need it, you may download the DLL file from [dll-files.com](https://www.dll-files.com/geos_c.dll.html) and place it to `C:/Windows/System32/geos_c.dll`

## Missing Visual Studio Build tools

If you get a warning complaining that Visual Studio Build tools are not available, there are 2 options:
- If you do not need to access a Microsoft SQL Server (via PyODBC) on your project, you can delete it from your `requirements.txt` file and run `pip install -r requirements.txt`
- If you need it, you may install Visual Studio Build tools from [their website](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
