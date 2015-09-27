_TODO: Add indications (error messages, etc) that you need to use this recipe to fix._

When using version 2.8.x of `wxPython`, if you are using version 1 of the `wx.lib.pubsub` API, you must explicitly select that version by importing `wx.lib.pubsub.setupv1` prior to the first import of `wx.lib.pubsub.pub`. When frozen by PyInstaller, `wxPython` cannot automatically select this version. In any case, newer versions of `wxPython` will require you to do this if you still need to use version 1 of the API.

```
import wx.lib.pubsub.setupv1
import wx.lib.pubsub.pub
```