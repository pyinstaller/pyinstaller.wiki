> $$\color{red}{\text{Note from maintainer}}$$
>
> This guide appears to be long out of date. Self signed certificates are no longer allowed.
> Users tell me good things about [this recipe](https://gist.github.com/txoof/0636835d3cc65245c6288b2374799c43) instead.

App bundles created by PyInstaller can be code signed on OS X.
## Create self-signed certificate for codesign
1. Use Apple Keychain utility: Open Applications > Utilities > Keychain Access.
1. From the Keychain Access menu, choose Certificate Assistant > Create a Certificate.
1. Pick up a unique name for the certificate e.g. `Code Signing Test`
1. Follow the rest of the wizard or the Apple [Code Signing Guide](https://developer.apple.com/library/mac/documentation/Security/Conceptual/CodeSigningGuide/Procedures/Procedures.html).

## Sign an App Bundle
1. `codesign` tool requires the signing certificate to be present in the Keychain.
1. Find out the certificate _Common Name_ that you used for creating the certificate. In my case it was `Code Signing Test`.
1. Make sure `Info.plist` contains items `CFBundleIdentifier` and `CFBundleName`. These two are essential for _codesign_. You could use PyInstaller option `--osx-bundle-identifier` to specify the identifier. By default it is the first script's basename. They should look like this:
   ```xml
   <plist version="1.0">
   <dict>
       <key>CFBundleIdentifier</key>
       <string>com.mycompany.department.appname</string>
       <key>CFBundleName</key>
       <string>CodeSignTest</string>
   </dict>
   </plist>
   ```
1. Use your certificate name in the following command to sign the .app bundle that pyinstaller created:
   ```
   codesign -s "Code Signing Test" MyAppName.app
   ```

## Common Issues
Some common error messages of `codesign` utility and how to solve them.

Issue: `code object is not signed at all`
* Codesign requires by default to have all subcomponents (Frameworks, plugins, etc.) already signed independently. This means that any of your subcomponents are not signed.
* With option `--deep` you can force codesign to sign even subcomponents.
* You can find more information at:
  * https://stackoverflow.com/questions/17263967/codesign-of-dropbox-api-fails-in-xcode-4-6-3-code-object-is-not-signed-at-all
  * http://furbo.org/2013/10/17/code-signing-and-mavericks/

Issue: `User interaction is not allowed.`
* This basically means that _codesign_ utility is not allowed to access certificates stored in Keychain.
* Enable access to Keychain:
```bash
security unlock-keychain ${HOME}/Library/Keychains/login.keychain
```

* Verifies access to Keychain:
```bash
security show-keychain-info ${HOME}/Library/Keychains/login.keychain
```

* If you still get this message even after unlocking Keychain, you probably need to allow codesign to access your certificate:
  1. Run the Keychain Access GUI
  1. Right clicking on your private key _Code Signing Test_ and select _Get Info_.
  1. Selecting the _Access Control_ tab and then select the _Allow all applications to access this item_ radio or the list of _Always allow access by these applications_ list.
* You can find more information at:
  * http://www.egeek.me/2013/02/23/jenkins-and-xcode-user-interaction-is-not-allowed/
  * https://stackoverflow.com/questions/577750/running-xcodebuild-from-a-forked-terminal/

Issue:
```bash
file.app/Contents/MacOS/file: bundle format unrecognized, invalid, or unsuitable
In subcomponent: file.app/Contents/MacOS/PyQt5/Qt/qml/QtQml/Models.2
```
* Your application is using Qt and its QML feature, check this page for more informations: [Recipe OSX Code Signing Qt](https://github.com/pyinstaller/pyinstaller/wiki/Recipe-OSX-Code-Signing-Qt).

## PyInstaller Fix Implementation
PyInstaller breaks OSX code signing because it appends python code at the end of the binary. Appending data at the end of executable breaks the Mach-o format structure. `codesign` utility complains with the following messages.

`the __LINKEDIT segment does not cover the end of the file (can't be processed)`

`file not in an order that can be processed (link edit information does not fill the __LINKEDIT segment)`

* Fix __LINKEDIT - File Size (offset + File size == exe size), VM Size- same as 'File Size'
* Fix LC_SYMTAB - String Table Size - last data in mach-o file (offset + size = exe size on the filesystem) - The data appended to the executable will be part of the 'String Table' (Last data section in Mach-O file).
* Example of using macholib library.

```python
from macholib.MachO import MachO

exe_data = MachO('executable')
# Fat binary could contain multiple architectures.
for h in exe_data.headers:
    # Access Mach-O load commands
    for c in h.commands:
        # 'c' is a tupple (command_metadata, segment, [section1, section2])
        c[0].get_cmd_name()
    # The 4th (last) 'LC_SEGMENT_64' is the __LINKEDIT segment.
    linkedit = h.commands[3]

# Change some header parameters.
# Write changes back.
file_object = open(exe_data.filename, 'rb+')
exe_data.write(file_object)
file_object.close()
```
* At run-time the bootloader has to skip the signature segment that is appended at the end of exe file by `codesign` tool.

## Other Links
* Related [discussion on PyInstaller mailing list](https://groups.google.com/forum/#!topic/PyInstaller/Rp6UUSJ7dP4)
* [ABI Mach-O File Format](http://developer.apple.com/documentation/Darwin/Reference/ManPages/man5/Mach-O.5.html)
* [OS X code signing doc](https://developer.apple.com/library/mac/documentation/Security/Conceptual/CodeSigningGuide/Introduction/Introduction.html)
* [How to get OSX codesign certificate](http://www.cocoabuilder.com/archive/cocoa/315419-how-to-get-mac-codesign-certificate.html)