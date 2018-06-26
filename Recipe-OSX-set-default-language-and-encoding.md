Use the ability to add to the Mac OSX info.plist [in the spec file](http://pyinstaller.readthedocs.io/en/stable/spec-files.html#spec-file-options-for-a-mac-os-x-bundle) to set the LANG and default character encoding via the [LSEnvironment](ation/General/Reference/InfoPlistKeyReference/Articles/LaunchServicesKeys.html#//apple_ref/doc/uid/20001431-106825) property, as follows:

~~~~
app = BUNDLE(
    exe,
    name='test.app',
    icon=None,
    bundle_identifier=None,
    info_plist={
        'LSEnvironment': {
            'LANG': 'de_DE.UTF-8',
            'LC_CTYPE': 'de_DE.UTF-8'
        }
    }
)
~~~~

This causes the LANG and LC_TYPE environment variables to be set before the bundled program is launched.