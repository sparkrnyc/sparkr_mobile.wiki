Welcome to the sparkr_mobile wiki!

```html
<ion-header>
  <ion-navbar>
    <ion-title>Sparkr</ion-title>
    <ion-buttons right>
      <button ion-button icon-only (click)="openModal()">
        <ion-icon name="menu"></ion-icon>
      </button>
    </ion-buttons>
  </ion-navbar>
</ion-header>
```

```javascript
this.authService.login(moduleId, details)
    .then( (user) => {

          console.log('user successfully logged in');
          /**
          // register app to the Ionic Push service
          // save push token to authenticated user.
          this.push.register().then((t: PushToken) => {
            // https://docs.ionic.io/api/client/push/#saveToken
            // token is associated with user
            return this.push.saveToken(t);
          }).then((t: PushToken) => {
            console.log('Token saved:', t.token);
          });

          // subscribe to Ionic Push notifications
          this.push.rx.notification().subscribe( (msg) => {
            console.log(msg.title + ': ' + msg.text);

            // handle notifications
            let alert = this.alertCtrl.create({
              title:'Push Notification on Register Callback: '+msg.title,
              subTitle: msg.text,
              buttons:['OK']
            });
            alert.present();

          });
          */

        loader.dismissAll();
        this.navCtrl.setRoot(TabsPage);

    }, (errors) => {
      console.log(errors);
    });
}
```

```html
<ion-tabs #myTabs >
  <ion-tab [root]="tab1Root" tabTitle="MySparkr" tabIcon="link" tabBadge="2" tabBadgeStyle="danger"></ion-tab>

```