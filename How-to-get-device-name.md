In order to use this spoon, you need to provide the `deviceName` parameter which can be acquired by doing the following:
1. Open up `PenTabletSettings` application
2. Export current configuration and name it `export1`
3. Make a small change in the config
4. Export current configuration and name it `export2`
5. Compare `export1` and `export2`
6. When you find your differences, scroll up a until you'll see a line that looks like this:
```
        <key>DEV_6298_3936</key>
        <dict>
```
The value within `key` tag is your `deviceName`. In the example above, it is `DEV_6298_3936`