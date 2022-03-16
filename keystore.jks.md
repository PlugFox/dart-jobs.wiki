
### Генерация `keystore.jks`

Windows
```bash
keytool -genkey -v -keystore ./android/keystore.jks -storetype JKS -keyalg RSA -keysize 2048 -validity 50000 -alias release
```

Mac
```bash
keytool -genkey -v -keystore ./android/keystore.jks -storetype JKS -keyalg RSA -keysize 2048 -validity 50000 -alias release
```


### Получить информацию из `keystore.jks`

Debug
```bash
keytool -list -v -keystore ~/.android/debug.keystore.jks -alias androiddebugkey -storepass android -keypass android 
```

Release
```bash
keytool -list -v -keystore ./android/keystore.jks -alias release
```
