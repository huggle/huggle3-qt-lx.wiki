# How to add a new ProTip

They are stored as string in localization files, so they can be easily translated with [translatewiki.net](https://translatewiki.net/wiki/Translating:Huggle) like any other text of the interface.

Create a merge request that contain a commit:

1. Add in `huggle/Localization/en.xml` file a new key `<string name="tip999">`, the n+1 number
2. Update in `huggle/resources.cpp` the `HUGGLE_PROTIP_COUNT` count