**Disclaimer:** Please note that this project is still under development, and these build instructions may be subject to change in future releases.

# Windows

1. Open a terminal at the project root and run the following commands one by one:

```
cd .\pie_menyu\
flutter build windows
cd ..\pie_menyu_editor\
flutter build windows
cd ../
del Release/
mkdir Release/
mv .\pie_menyu_editor\build\windows\x64\runner\Release\ .\Release\PieMenyuEditor
mv .\pie_menyu\build\windows\x64\runner\Release\ .\Release\PieMenyu\
```

# Linux

1. Open a terminal at the project root and run the following commands one by one:

```
cd ./pie_menyu/
flutter build linux
cd ../pie_menyu_editor/
flutter build linux
cd ../
rm -rf Release/
mkdir Release/
mv ./pie_menyu_editor/build/linux/x64/runner/Release/ ./Release/PieMenyuEditor
mv ./pie_menyu/build/linux/x64/runner/Release/ ./Release/PieMenyu/
```

2. After completing the steps above, you should find the built executables within the following directory structure:

```
project_root/
  Release/
    PieMenyu/
      <built_executables>
    PieMenyuEditor/
      <built_executables>
```