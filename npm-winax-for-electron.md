```
npm install --global --production windows-build-tools@4.0.0

Configuring VCTargetsPath

We're almost there. Now we need to tell the MSBUILD to use default props in the located folder. To do so, we'll need to edit or create the VCTargetsPath variable in registries. Do the following:

    Type regedit in windows search
    Navigate to HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\MSBuild\ToolsVersions\4.0
    Create/update string value key VCTargetsPath and set it to $(MSBuildExtensionsPath32)\Microsoft.Cpp\v4.0\


npm config set msvs_version 2017 --global
npm install winax
npm rebuild winax --runtime=electron --target=9.0.5 --disturl=https://atom.io/download/atom-shell --build-from-source
```