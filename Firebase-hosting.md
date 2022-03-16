
### Публикация в firebase

Serve
```bash
firebase login
cd build/web
firebase serve --only hosting -p 80 --project "dart-job"
```

Develop preview
```bash
firebase login
cd build/web
firebase hosting:channel:deploy CHANNEL_NAME --project "dart-job"
```

Production
```bash
firebase login
cd build/web
firebase deploy --only hosting --project "dart-job" -m "<Описание ручного релиза>"
```

### Использование firebase

### Firestore
https://firebase.flutter.dev/docs/firestore/usage/
https://firebase.google.com/docs/firestore/manage-data/structure-data

