* Related discussion: https://groups.google.com/forum/#!topic/PyInstaller/Rp6UUSJ7dP4
* ABI Mach-O File Format: http://developer.apple.com/documentation/Darwin/Reference/ManPages/man5/Mach-O.5.html
* UPX contains some fixes for osx signing: http://upx.sourceforge.net/upx-news.txt
* OSX codesigning doc: https://developer.apple.com/library/mac/documentation/Security/Conceptual/CodeSigningGuide/Introduction/Introduction.html
* How to get OSX codesign certificate: http://www.cocoabuilder.com/archive/cocoa/315419-how-to-get-mac-codesign-certificate.html

## Create self-signed certificate for codesign
1. Use Apple Keychain utility: Open Applications > Utilities > Keychain Access.
1. From the Keychain Access menu, choose Certificate Assistant > Create a Certificate.
1. Pick up a unique name for the certificate e.g. `Code Signing Test`
1. Follow the rest of the wizard. or the Apple [Code Signing Guide](https://developer.apple.com/library/mac/documentation/Security/Conceptual/CodeSigningGuide/Procedures/Procedures.html)

## Sign an App Bundle
1. `codesign` tool requires the signing certificate to be present in the Keychain.
1. Find out the certificate `Common Name` that you used for creating the certificate. In my case it was `Code Signing Test`
1. Use the following command to sign the .app bundle that pyinstaller created:
`codesign -s "Code Signing Test`