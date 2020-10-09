## Slackトークンの取得
出勤・退勤時のメッセージ投稿のため、Slackアプリを作成しトークンを取得します。

Slackアプリを作成するため、以下のURLにアクセスし、Slackアプリケーションページを開きます。  
[https://api.slack.com/apps](https://api.slack.com/apps)

1. **Create New Appボタン**を押下します。
![00](images/slack/c00.png)

2. **App Name**とメッセージ投稿先の**Workspace**を指定します(**App Nameは自由に名前を付けてかまいません**)。
![00](images/slack/c01.png)

3. メッセージ投稿の権限をSlackアプリに割り当てるため**Permissions**を開きます。
![00](images/slack/c02.png)

4. **Scopes**の**User Token ScopesのAdd an OAuth Scopeボタン**から**chat:write**(メッセージ投稿のため)と**users.profile:write**(ステータス変更のため)を追加します(※Bot Token Scopesではありません)。
![00](images/slack/c03.png)

5. スコープ設定後、左の**Install App**メニューから画面遷移をし、 **Install App to Workspaceボタン**を押下します。
![00](images/slack/c04.png)

6. 画面の内容を確認し、**Authorizeボタン**を押下します。
![00](images/slack/c05.png)

7. [MyレコーダーChromeアシスタント](https://chrome.google.com/webstore/detail/pifbdpooppfkllaiobkaoeocbfmpabaj/)から出勤・退勤メッセージの投稿やステータスの更新ができるように**OAuth Access Token**をコピーします。
![00](images/slack/c06.png)

## Chrome拡張の設定
[MyレコーダーChromeアシスタント](https://chrome.google.com/webstore/detail/pifbdpooppfkllaiobkaoeocbfmpabaj)のChrome拡張からSlack通知ができるように連携します。

1. Chromeブラウザからインストール済みの **[MyレコーダーChromeアシスタント](https://chrome.google.com/webstore/detail/pifbdpooppfkllaiobkaoeocbfmpabaj)アイコンを右クリック** します。
![00](images/chrome/b00.png)

2. コンテキストメニューから**オプション**を選択します。
![00](images/chrome/b01.png)

3. **ユーザーとして通知する**のチェックボックスにチェックを入れ、メッセージ通知先チャンネル(空白区切りで複数指定可)や出勤メッセージ、退勤メッセージ、**OAuth Access Token**を入力します。
![00](images/chrome/b02.png)