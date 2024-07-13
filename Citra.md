## Emulation Station Desktop Edition (ES-DE) Note
This emulator has some minor quirks when trying to load from ES-DE. You have to edit the es_find_rules.xml file to point to the proper CITRA location. When I attempted to move Citra from the dmg to my Applications folder it wouldn't accept it unless it was altogether. So I renamed the HEAD folder to citra then I went into this file located at: 

`/Applications/ES-DE.app/Contents/Resources/resources/systems/macos/es_find_rules.xml `

and edited the Citra path to look like this:

```
<emulator name="CITRA">
        <!-- Nintendo 3DS emulator Citra -->
        <rule type="staticpath">
            <entry>/Applications/citra/citra-qt.app/Contents/MacOS/citra-qt</entry>
            <entry>/Applications/Citra/nightly/citra-qt.app/Contents/MacOS/citra-qt</entry>
            <entry>/Applications/Citra/canary/citra-qt.app/Contents/MacOS/citra-qt</entry>
        </rule>
</emulator>
```

I only had to update the first line as it was missing the 'citra' part after Applications but before citra-qt.app. Once I updated this ES-DE could find the emulator all over again. 